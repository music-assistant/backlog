# Queues that can move between players

Status: the route in four steps is agreed (2026-12-17); the open decisions are settled per step. Step 1 is being built (#667). Epic: #666. This is the technical companion of the epic on the project board.

Based on read-only audits of the server, the clients and the stored data (server `dev` at `4a836bfaa`, 2026-12-13).
The section "Taking the leader out of a group" was added on 2026-12-16 and checked on server `dev` at `c442d2a3e` and frontend `main` at `a55b2b1b7`.
Step 1 was recounted on server `dev` at `a13e603fb` (2026-12-17); its numbers below are from that recount.

---

## Part 1: the story

### The problem

In Music Assistant every player has its own queue, and that queue is tied to the player for good. It has the same name inside the server, so a player cannot let go of its queue or take another one. Users run into this in three ways:

- **Moving music wipes the other player's queue.** You play an album in the kitchen and move it to the living room. The living room had its own queue, say a playlist half way through. That playlist is gone: the kitchen's music replaces it.
- **A Sonos group loses its leader in the Sonos app.** Someone takes the speaker that leads the group out of the group in the Sonos app. The other speakers play on, but Music Assistant has to copy the queue to the new leader and start the track again where it was. For a group player's queue it simply stops.
- **Taking the leader out of a group.** When you remove the speaker that leads a group you made in Music Assistant, the app first asks "Keep playing" or "Stop and ungroup". With "Keep playing" the queue is copied to another member: the music stops for a moment and starts again, and the queue that member had of its own is lost. When the music was stopped there is no question: the whole group is broken up and the queue stays behind on the speaker that left.

All three come from the same root: the queue cannot change hands, so it gets copied, and the copy overwrites what was there.

### The solution in plain words

A queue becomes a thing of its own, with its own name. A player is *attached* to a queue and can be *detached* from it. Moving music to another player then means: attach the queue to that player. Nothing is copied, and the other player's own queue is kept. When the leader of a group leaves, the queue is attached to the new leader. Again nothing is copied.

### What users will notice, step by step

1. **Groundwork.** Nothing. This step only reorganises the server.
2. **Queues get their own names.** Still nothing in Music Assistant itself. People who use Home Assistant need the updated integration, or two queue switches (crossfade and autoplay) stop working. Automations that read the queue's id see a different value.
3. **Moving music no longer wipes anything.** Moving music to another player keeps that player's own queue. Taking the leader out of a group no longer costs the new leader its queue, and it works like taking out any other speaker: no question, the speaker leaves and the others keep the music, also when it was stopped. The short stop and restart stay as they are today.
4. **No stop when the leader leaves (optional).** Where the speakers allow it, the music plays on without a gap when the leader leaves a group. This is a nice-to-have, not a goal.

### The challenges

- **Breadth.** About 220 places in the server use the player's id as the queue's id. Almost all of them are simple, but they all have to change, and about 360 tests assume the two are the same.
- **Stored data.** Saved queues and queue settings are filed under the player. They have to move once, safely. If that gets too complicated, everyone simply starts with a fresh, empty queue.
- **Older apps.** Apps and integrations that do not know about the change must keep working as well as possible.
- **Safety while music plays.** Some code guards a queue by locking its player. Once the queue can change player, that guard has to follow.
- **Restricted users.** Who may see or control a queue is today decided by its player. A queue without a player needs a rule of its own.

### What it asks of others

- **Web frontend:** about ten small fixes, shipped together with the server in step 2. In step 3 the "Keep playing / Stop and ungroup" question goes away for taking a speaker out of a group.
- **Mobile app:** very little, if the server keeps one detail the app relies on (see part 2). Otherwise an app release must come before step 2.
- **Home Assistant integration:** an update before or with step 2, for the crossfade and autoplay switches and for diagnostics.
- **Python client:** a way to find a player's queue, and a small cleanup when a player is removed.
- **Shared data models:** a field that says which player a queue is attached to, and an event for a removed queue.

### What must not be blocked, and what is out of scope

- The "Move here" and "Join" actions of 2.11 keep working at every step.
- Home Assistant's "transfer queue" action, the python client and scripts that pass a player id keep working.
- Later ideas stay possible: several queues per player, or a queue that follows a person from room to room.
- **Out of scope:** a seamless hand-over as a must-have; a new screen to browse parked queues.

---

## Part 2: the technical plan

### Today, in short (checked in the code)

- A queue is created in `PlayerQueueController.on_player_register` with `queue_id = player.player_id`, restored from two cache rows keyed by that id (`CACHE_CATEGORY_PLAYER_QUEUE_STATE = 0`, `..._ITEMS = 1`, `player_queues/constants.py:140-141`). Its settings live in the config node `player_queues/<player_id>`.
- `_active_source` in `models/player_state.py:939` falls back to `inputs.player_id`; `_source_list` (`:981-985`) adds the "Music Assistant Queue" entry with `id=player_id`; `_active_queue` (`:1277`) falls back to the queue under the player id.
- `transfer_queue` (`player_queues/controller.py:1516`) stops the source, and `_hand_over_queue` (`:3864`) clears the source and calls `update_items(target, source_items)`: the target's own items are replaced.
- The ad-hoc leader hand-over (`players/group_commands.py:373`, `_transfer_ad_hoc_leadership`) uses `transfer_queue` and then resumes, "accepting a brief audio gap".
- Sonos: `_hand_over_moved_group` (`providers/sonos/player.py:2163`) handles a group moved outside MA. For the player's own queue it calls `transfer_queue` and then `play_index` at the position; for a group player's queue it stops. `can_hand_over_session` (`:439`) is the separate, seamless path for an MA sync group, and only while the item is served in parts (`_plays_item_in_parts`).
- `helpers/api.py:41` treats every `queue_id` argument as a player id ("a queue shares the id of its player"). The websocket filter (`webserver/websocket_client.py:629-642`) compares `QUEUE_*` event ids with `player_filter`.
- `PlayerQueue` in the models has no `player_id` field, and there is no queue-removed event.
- The player–queue binding is not stored anywhere: it is the shared id.

### The four steps

**Step 1: route everything through a binding.**
- *Change:* add one binding in the queue controller, `queue_id_for(player_id)` and `player_id_for(queue_id)`, and run 198 sites through it: 154 mechanical ones, 19 with a runtime risk (mostly locks), 22 design-decision sites that read the same under every option, and the 3 resolver sites of decision 9. Both methods return the id they are given, also for an id they do not know (a live source uses its player's id as source id).
- *PRs:* (1) the binding and the queue controller, (2) players, models, streams and the websocket filter, (3) the providers, (4) the test-only mode below. 2 and 3 depend on 1 only.
- *Why it changes no behaviour and needs no migration:* every lookup returns the id it returned before, nothing new is stored, no key and no API result changes.
- *User notices:* nothing.
- *Clients:* none.
- *Tests:* no assertion changes. Tests that mock the server need an identity binding on the mock (an estimated 35-45 files). A test-only mode, `--distinct-queue-ids`, makes the binding hand out a prefixed queue id and reports every prefixed id that reaches the players' registry or locks: a missed site. A missed lock site shows in no other way, it takes a fresh lock that nothing shares.

**Step 2: random queue ids.**
- *Change:* a new queue gets a random short id, without `:` or `/` (see decision 9); the binding is stored. Settle decisions 2, 4, 10, 11, 12, 13 and 14 here. Players still keep exactly one queue each.
- *User notices:* nothing in MA. HA with an old integration loses the crossfade and autoplay queue switches; `active_queue` and `get_queue`'s `queue_id` change format.
- *Stored data:* per queue, generate an id and store the binding; re-key both cache rows and rewrite `queue.queue_id` in the state row; move the config node `player_queues/<player_id>` and rewrite its `queue_id`. Item `queue_id`s can be rewritten on load. Decided: when the migration gets too complicated, everyone gets a fresh, empty queue. Either way the step must be idempotent and must never raise. Open: where the binding is stored. Two candidates: the queue's saved state row, which already holds `queue_id` and is kept as user data, or the queue's config node next to its settings.
- *Clients:* frontend (same release), HA integration, python client and models before or with it; mobile app depends on decision 2.
- *Tests:* update the ~360 test functions that use one literal for both ids (most stay green if the resolver of decision 9 accepts player ids); a migration test against a stored state from the current release.

**Step 3: transfer becomes re-attach.**
- *Change:* `transfer_queue` attaches the source queue to the target instead of copying. The ad-hoc leader hand-over and the Sonos `_hand_over_moved_group` use the same attach. A leader that is taken out of its group on request hands over a stopped queue as well (see "Taking the leader out of a group"). Settle decisions 1, 3, 5, 6, 7 and 8 here.
- *User notices:* the target's own queue survives a move. When the leader leaves a group, the group's queue goes to the new leader, whose own queue is kept as well. The stop and restart stay.
- *Stored data:* the stored binding changes at runtime; nothing new.
- *Clients:* the frontend should follow a queue to its new player through the new `player_id` field (today `player_group_playback.ts` looks it up under the player id), and drops its question when a leader is taken out of a group. HA's `transfer_queue` action keeps its signature; only its effect on the target changes.
- *Tests:* transfer, the ad-hoc leader hand-over and the Sonos moved-group tests, now asserting that the target's queue is kept; the leader leaving with a stopped queue, per way of leaving.

**Step 4 (optional): seamless leader hand-over in ad-hoc groups.**
- *Change:* when the leader leaves and the protocol can hand over (`can_hand_over_session`: Snapcast, AirPlay, Sendspin; Sonos under conditions), re-attach the queue without stopping its stream, as `sync_group/player.py` `_move_session` already does for a fixed group.
- *User notices:* no gap when the leader leaves.
- *Stored data:* none.
- *Clients:* none.
- *Tests:* scenario tests per protocol; this step carries the runtime risks below.
- *Note:* the audit's finding holds: what ties a running stream to its renderer (stream URLs with the player id, the output plan, the flow clock, `next_item_id_enqueued`) does not depend on the ids being equal. Random ids do not make this step smaller.

### Taking the leader out of a group

Added after a report from the group panel: someone unchecked the selected leader of a playing group of two, expected the speaker to leave and the music to play on, got the question and chose "Stop and ungroup", which stops the whole group.

**Today:**
- One rule decides, `_hands_over_leadership` (`players/grouping_plan.py:1782`). A leader that is removed from its own group hands its queue to a remaining member only when that queue is its own and not idle (`queue.state != PlaybackState.IDLE`, `:1812`). Otherwise the whole group is dissolved and the leader stopped (`stop_after`, `:1565`), and the queue stays on the leader, items and all.
- The hand-over is `_transfer_ad_hoc_leadership` (`players/group_commands.py:373`): the server elects the new leader (`elect_ad_hoc_leader`, `grouping_plan.py:616`), copies the queue with `transfer_queue`, regroups the others and resumes when it was playing. `transfer_queue` refuses a queue without items (`QueueEmpty`, `player_queues/controller.py:1581`).
- Every way of leaving runs through that one rule. The member list in the apps uses `players/cmd/set_members`, which has an API entry of its own (`_api_cmd_set_members`, `group_commands.py:316`). Power off (`power.py:473`), a device that reports itself off (`group_commands.py:297`), an external source that takes over the leader (`audio_sources.py:235`) and Home Assistant's unjoin all use `cmd_ungroup`, which the planner turns into the same member change (`grouping_plan.py:1626`).
- The web frontend asks "Keep playing / Stop and ungroup" when the leader is unchecked or powered off while its queue is not idle (`requestGroupPlaybackConfirmation`, `src/helpers/player_group_playback.ts`). "Stop and ungroup" removes every member. After "Keep playing", `followPlaybackTransfer` finds the new leader by looking for the moved `queue_item_id` in `api.queues[<player id>]` of each member.

**Decided (2026-12-16):**
1. When the leader is taken out of its group on request, a stopped queue that holds items goes to the remaining speakers too, not only a playing or paused one.
2. That holds for taking it out on request only: unchecking it in the member list. Power off, a device that reports itself off, an external source that takes over the leader and Home Assistant's unjoin keep today's rule. Otherwise an automation that switches everything off at night leaves the queue on another speaker.
3. The question goes away for taking a speaker out: the speaker leaves, the others keep the music, the selection follows.
4. This is built as part of this plan, not as a separate server fix.

**Where it lands: step 3.** Today the hand-over is a copy that overwrites the new leader's own queue. For music that plays, that is the price of keeping it playing. For a stopped queue it would wipe a queue while nothing plays. Once the hand-over is a re-attach nothing is lost, so the rule can widen and the question can go.

**Open:**

| Question | Options | Recommendation and reason |
|---|---|---|
| Where does "on request" live? | (a) the server: `_api_cmd_set_members` tells the planner that the removal was asked for, and `_hands_over_leadership` then also hands over a stopped queue with items; (b) the frontend elects the new leader and regroups itself | (a): electing and regrouping stay in one place, the mobile app and other clients behave the same, and with three or more speakers (b) needs two calls that can fail half way. |
| A leader with an empty queue | (a) the group is dissolved, as today; (b) the remaining speakers stay grouped under a new leader | (b), for taking out on request: a re-attach does not need items, and unchecking one speaker of three then never breaks up the other two. |
| Powering off the leader in the app while it plays | (a) keep the question there; (b) drop it there too | (a): "off" can mean this speaker or the music, taking a speaker out can not. |
| The queue of the speaker that left | follows decision 5 | Input for decision 5: with (a) the speaker starts empty, as it does today after a hand-over; with (b) it gets the new leader's former queue. |

**Clients:**
- *Web frontend:* since music-assistant/frontend#3663 it selects the first remaining speaker at once when the selected speaker is unchecked, and corrects to the speaker that got the queue when the server elected another one. That needed no server change and fits this plan. Its lookup under the player id is one of the ten sites of step 2; with `PlayerQueue.player_id` (decision 14) the frontend reads the queue's player and no longer has to guess. The question for taking out goes in step 3.
- *Mobile app and other clients:* with option (a) above, anything that removes members through `players/cmd/set_members` gets the same behaviour without a change.

### The 14 design decisions

What is already decided is marked **Decided**. Everything else is a recommendation and still open.

| # | Question | Options | Recommendation and reason | Step |
|---|---|---|---|---|
| 1 | Which queue does a player get, and what happens to it when the player is disabled, removed or merged? | (a) every player gets one queue at registration and the queue is deleted with it; (b) queues are made on demand | (a): closest to today. A parked queue (see 5) is deleted when its last player is deleted. | 2–3 |
| 2 | A player without a queue; the `source_list` entry under the player id | (a) keep the entry's id as the player id; (b) move it to the queue id | (a) in step 2: old mobile apps keep working (`Player.kt:53`); frontend and HA are updated to match the entry through the binding. Revisit (b) once the apps have moved. With the swap of decision 5, a player is never without a queue. | 2 |
| 3 | A detached queue's state (`active`, `display_name`, `available` come from the player) | (a) idle, unavailable, last player's name; (b) never detached | Follows from 5: with a swap, (b) and nothing to decide. | 3 |
| 4 | Permissions and the websocket filter for restricted users | (a) map the queue to its attached player and check `player_filter`; (b) add an owner rule via `PlayerQueueData.userid` | (a), and admin-only for a detached queue. **Decided:** the websocket filter is not seen as a blocker. | 2 |
| 5 | Transfer: what happens to the target's own queue? | (a) parked, detached; (b) swapped: the source player gets the target's queue | **Decided:** transfer is a re-attach and the target's queue survives. Open between (a) and (b): (b) keeps "one player, one queue" true at all times, which makes 2, 3 and part of 4 disappear; (a) needs a retention rule and a way to get a parked queue back. | 3 |
| 6 | Should `select_source(<queue id>)` become an attach? | (a) yes; (b) keep as a source switch | (a): it already means "this player plays that queue" (`audio_sources.py:744-746`). | 3 |
| 7 | Queue fields that depend on the device (`crossfade_available`, `flow_mode`, volume normalisation) | (a) recompute on attach; (b) move to the player | (a) for the derived fields; volume normalisation stays a queue setting for now. | 3 |
| 8 | Sleep timer: player or queue? | (a) player; (b) queue | (a): it is about a room going quiet. | 3 |
| 9 | The API resolver treats queue ids as player ids | (a) keep accepting a player id for queue arguments, resolving to the attached queue; (b) queue ids only | **Decided:** (a). It keeps HA, the python client and scripts working. A queue id must not collide with a player id, and must not contain `:` (the queue's item URIs are split on it) or `/` (it is a segment of the stream routes). | 1–2 |
| 10 | Live sessions pass the player id as `queue_id` (`live_sources.py:500, 785`) | (a) a field of their own; (b) keep | (a): mechanical. | 2 |
| 11 | The Snapcast control script sends `players/cmd/*` with the queue id | (a) give it the player id at stream start; (b) let the resolver accept queue ids for player commands | (a): a resolver in that direction is ambiguous once a queue can move. | 2 |
| 12 | Play history per queue or per player | (a) per player; (b) per queue | (a): "what played in the kitchen". Old rows already hold player ids, so no migration of `media_progress`/`play_history`. | 2 |
| 13 | Plex Connect: does its queue sync follow the player or the queue? | (a) player; (b) queue | (a): its Plex client belongs to an MA player. | 2 |
| 14 | Models: no `PlayerQueue.player_id`, no queue-removed event | add both / add only `player_id` | Add both: clients can then match a queue to its player without `get_active_queue`, and drop it cleanly. | 2 |

### Sizes (server sites from the recount; the rest from the audit, ±10%)

| What | Size |
|---|---|
| Server sites, mechanical | 154 |
| Server sites needing a design decision | 51 sites, 14 decisions; 22 of them go through the binding in step 1 |
| Server sites with a runtime risk | 19 |
| Tests using one literal for both ids | 30 files, ~360 functions |
| Tests passing a player-id variable as queue id | 26 files, 61 sites |
| Stored data | 2 cache rows per queue; config node `player_queues/<player_id>`; `queue_id` column in `media_progress` and `play_history` |

### Runtime risks

| Risk | First matters in |
|---|---|
| Locks keyed by the queue id as if it were a player id (`get_group_and_player_lock(queue_id)` in `helpers.py`, `stream_end.py`, `stream_slots.py`, `playback_tracker.py`; `stream_feeder.py:255`; `controller.py:1565`). A missed site locks nothing and races silently. | Step 2 |
| Fake-pause state and `active_mass_source` live on the player but are looked up by queue id (`controller.py:2715, 3053`). | Step 2 |
| Ids captured before an await act on the old player after a re-attach: `players/helpers.py:206`, the pause watch holding a `Player` (`controller.py:3210-3224`), the 1 s timer in `stream_feeder.py`, the Sendspin `autostart_queue_id` (`sources.py`), the deferred Sonos and WiiM lock tasks. | Step 3 |
| Shared streams look up their owning player from `media.source_id` (`streams/controller.py:765, 1259`). | Step 2 |
| The `session_id` re-check only catches a move that starts a new session. A seamless move keeps the session, so queue actions need serialising by the queue itself or by the player lock re-resolved after each await. | Step 4 |

### Client impact

| Client | What breaks against a new server | When it must move |
|---|---|---|
| Web frontend | 10 sites, among them the play state on player cards (`PlayerCard.vue:361`), following a transfer (`player_group_playback.ts:116`) and the party guest view | Same release as step 2 (ships with the server) |
| Mobile app | Safe if the queue's `source_list` entry stays under the player id; otherwise old apps hide the queue as an "external source" | Before step 2 only if decision 2 is (b) |
| Home Assistant | Crossfade and autoplay queue switches unavailable (`switch.py`), queue missing in diagnostics, `active_queue`/`queue_id` change format | Before or with step 2 |
| Python client | `get(player_id)` returns None; stale entry after `PLAYER_REMOVED` | Before or with step 2 |
| Models | Needs `PlayerQueue.player_id` and a queue-removed event | Before step 2 |
| Desktop app, tvOS | Safe while `active_source` holds the queue id whenever a queue plays | No change needed |
| In-repo: Snapcast control script, Plex Connect | See decisions 11 and 13 | With step 2 |

### Out of scope

- A seamless hand-over as a requirement (step 4 is optional).
- A UI to browse or restore parked queues (only relevant if decision 5 is (a)).
- The streaming usage-policy guards in the repo's CLAUDE.md: this plan does not touch them.
