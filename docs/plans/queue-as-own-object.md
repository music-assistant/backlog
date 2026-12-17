# Queues that can move between players

Status: the route in four steps is agreed and all four are in scope; the design decisions are taken (2026-12-17). A step's plan reports it when the code forces something else. Step 1 is being built (#667). Epic: #666. This is the technical companion of the epic on the project board.

Based on read-only audits of the server, the clients and the stored data (server `dev` at `4a836bfaa`, 2026-12-13).
The section "Taking the leader out of a group" was added on 2026-12-16 and checked on server `dev` at `c442d2a3e` and frontend `main` at `a55b2b1b7`.
Step 1 was recounted on server `dev` at `a13e603fb` (2026-12-17); its numbers below are from that recount.
The section "Queue ids on the wire" was added on 2026-12-17 after a read-only sweep of server `dev` at `ce92cbe95`; its site counts are from that sweep and are recounted in the plan of step 2.

---

## Part 1: the story

### The problem

In Music Assistant every player has its own queue, and that queue is tied to the player for good. It has the same name inside the server, so a player cannot let go of its queue or take another one. Wherever music has to go to another player, the queue is copied and the music stops and starts again. Users run into this in two ways:

- **A Sonos group loses its leader in the Sonos app.** Someone takes the speaker that leads the group out of the group in the Sonos app. The other speakers play on, but Music Assistant has to copy the queue to the new leader and start the track again where it was. For a group player's queue it simply stops.
- **Taking the leader out of a group.** When you remove the speaker that leads a group you made in Music Assistant, the queue is copied to another member: the music stops for a moment and starts again. Until music-assistant/frontend#3666 the app first asked "Keep playing" or "Stop and ungroup". When the music was stopped, the whole group is broken up and the queue stays behind on the speaker that left.

Both come from the same root: the queue cannot change hands, so it gets copied. Moving music by hand ("Move here") is the same copy.

### The solution in plain words

A queue becomes a thing of its own, with its own name inside the server. A player is *attached* to a queue. Moving music to another player then means: the two players swap queues, and the queue that ends up on the player the music left is emptied. Nothing is copied. When the leader of a group leaves, the group's queue goes to the new leader the same way.

Apps do not see the new name. To them a queue keeps the id of the player it is on, as today.

**Dropped (2026-12-17):** keeping the queue the other player had of its own. A move replaces it, as it does today. Because a move is built as a swap, keeping it later is a small change.

### What users will notice, step by step

1. **Groundwork.** Nothing. This step only reorganises the server.
2. **Queues get their own names inside the server.** Nothing: apps, Home Assistant and scripts see the same ids as today.
3. **Moving music becomes a swap.** A move looks the same as today. Taking the leader out of a group works like taking out any other speaker: the speaker leaves and the others keep the music, also when it was stopped, and with an empty queue the others stay grouped. The short stop and restart stay as they are today.
4. **No stop when the leader leaves.** Where the speakers allow it, the music plays on without a gap when the leader leaves a group.

### The challenges

- **Breadth.** About 220 places in the server use the player's id as the queue's id. Almost all of them are simple, but they all have to change, and about 360 tests assume the two are the same.
- **Stored data.** A saved queue and its settings move once from their player's id to the queue's own id, and the link between the two is stored. A saved queue that cannot be moved or read starts empty, and settings that cannot be moved start at the defaults.
- **Older apps.** They must not notice. The server shows every queue under its player's id and accepts that id wherever a queue is asked for. One missed spot would show an app an id it does not know; a test guards against that.
- **Safety while music plays.** Some code guards a queue by locking its player. Once the queue can change player, that guard has to follow.
- **Restricted users.** Who may see or control a queue is decided by the player it is on, as today. Every queue always has one.

### What it asks of others

- **Web frontend:** nothing for the ids. The "Keep playing / Stop and ungroup" question is removed (music-assistant/frontend#3666). In step 3 the selection also follows a stopped queue to its new leader.
- **Mobile app, Home Assistant integration, Python client:** nothing.
- **Shared data models:** one additive release, so the server can show a queue under its player's id.

### What must not be blocked, and what is out of scope

- The "Move here" and "Join" actions of 2.11 keep working at every step.
- Home Assistant's "transfer queue" action, the python client and scripts that pass a player id keep working.
- Later ideas stay possible: several queues per player, a queue that follows a person from room to room, a queue that is kept without a player. They need a queue id that apps can see. That comes as an extra field then, which does not break older apps.
- **Out of scope:** keeping the target's own queue on a move; a screen to browse parked queues.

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

**Step 2: internal queue ids.**
- *Change:* a queue gets a random id with a fixed prefix, without `:` or `/` and never equal to a player id (see decision 9). Inside the server everything uses that id. At the API edge the server shows the id of the player the queue is attached to, and accepts it back (see "Queue ids on the wire"). Decisions 2, 4, 9, 10, 11, 12 and 13 land here. Players still keep exactly one queue each.
- *User notices:* nothing.
- *Stored data:* **decided (2026-12-17):** move, with a fallback. The link between a player and its queue is stored in the config (`player_queue_ids`). The two cache rows and the config node `player_queues/<id>` move once from the player's id to the queue's id, per player, when it first registers on the new version; the queue's settings travel with it from then on. The link is on disk before a cache row moves and the two rows move together, so an interrupted move is finished at the next start. The move never raises: rows that cannot be moved or read give an empty queue, a node that cannot be moved gives the default settings. `media_progress` and `play_history` keep player ids (decision 12).
- *Downgrade:* an older version finds nothing under the player's id, so it shows empty queues with default queue settings. At the next upgrade, what the older version stored replaces what the new version had, except that a queue it left empty does not erase a filled one.
- *Clients:* none. Models: one additive release with the export hook.
- *Tests:* a leak test that fails on any id field of an outbound message that carries the id prefix; API tests that pass player ids for queues (the existing ones do); migration tests that restart from what was on disk at every point of the move, and an upgrade of an install written by the current release. The `--distinct-queue-ids` mode of step 1 keeps guarding the inside.

**Step 3: transfer becomes a swap.**
- *Change:* `transfer_queue` swaps the bindings of the two players and clears the queue that lands on the source. The ad-hoc leader hand-over and the Sonos `_hand_over_moved_group` use the same swap. What travels is what travels today: the items, the position, shuffle, repeat and the crossfade override. Queue settings (crossfade, autoplay, default enqueue options, pause timeout) stay with the player, and the queue fields that depend on the device are recomputed (decision 7). The swap signals both queues and both players, so the caches of clients, keyed by player id, refresh. A leader that is taken out of its group on request hands over a stopped queue as well, and with an empty queue the others stay grouped (see "Taking the leader out of a group"). Decisions 1, 3, 5, 6, 7 and 8 land here.
- *User notices:* a move looks as it does today. A leader leaves its group like any other speaker. The stop and restart stay.
- *Stored data:* both state rows are saved under their new player; nothing new.
- *Clients:* the frontend also follows a stopped queue to its new leader. Its follow matches on `queue_item_id`, which a swap keeps. HA's `transfer_queue` action keeps its signature and its effect.
- *Tests:* transfer, the ad-hoc leader hand-over and the Sonos moved-group tests; the leader leaving with a stopped and with an empty queue, per way of leaving; no id with the prefix leaves the server during a swap.

**Step 4: seamless leader hand-over in ad-hoc groups.** In scope since 2026-12-17.
- *Change:* when the leader leaves and the protocol can hand over (`can_hand_over_session`: Snapcast, AirPlay, Sendspin; Sonos under conditions), re-attach the queue without stopping its stream, as `sync_group/player.py` `_move_session` already does for a fixed group.
- *User notices:* no gap when the leader leaves.
- *Stored data:* none.
- *Clients:* none.
- *Tests:* scenario tests per protocol; this step carries the runtime risks below.
- *Note:* the audit's finding holds: what ties a running stream to its renderer (stream URLs with the player id, the output plan, the flow clock, `next_item_id_enqueued`) does not depend on the ids being equal. Internal ids do not make this step smaller, but they are what lets a running stream keep pointing at its queue while the queue changes player.

### Queue ids on the wire

**Decided (2026-12-17):** clients keep seeing a queue under the id of the player it is attached to. The random id stays inside the server. This holds because every player always has exactly one queue (decision 1) and a move is a swap (decision 5): every queue has exactly one player at any time.

| Direction | What | Where |
|---|---|---|
| Out | `PlayerQueue.queue_id`, `QueueItem.queue_id`, `PlayerMedia.source_id`, `Player.active_source` | the models: a context variable that only the server's API outputs set, read in the serialization hooks. This is how image proxy ids and translations are filled in today. Unset means untouched, so cache writes and clients that use the models are not affected. |
| Out | the `object_id` of the `QUEUE_*` events | the websocket event handler, before the filter for restricted users, which then compares player ids as it does today |
| Out | plain dicts: the data of the "stream held" error, the results of the party provider | where they are built |
| In | the queue arguments of every command (`player_queues/*`, `config/player_queues/*`, the two play history commands, `ai_radio/queue_dj/set`) | the API argument resolver: `queue_id_for(resolve_player_id(value))` |
| In | source arguments that can name a queue (`select_source`, `resume`, `shuffle`, `repeat`) | at the command |
| Not translated | stream URLs, Sonos `mass:` ids, Squeezelite metadata, events to subscribers inside the server, the Snapcast control channel | these are round trips into the server. They carry the internal id, which does not change on a move. |

Rules:
- A value that is not a queue id (an external source, a live session's player id) passes unchanged, in both directions: the rule of step 1's binding.
- The id is translated when a message is serialized, so it names the player the queue is on at that moment.
- The reverse lookup keeps every id the process handed out. Otherwise the event for a removed queue would show the internal id.
- A missed spot outbound shows clients an internal id, which the leak test catches. A missed spot inbound fails with an unknown queue.

Checked in the code: the three API outputs (websocket results, websocket events, HTTP) already set the two existing context variables around serialization, and hooks on nested objects run (tried with mashumaro 3.22). From the sweep, to be recounted: about 25 server sites and four model hooks.

**Limit:** a queue without a player has no id to show. A parked queue, several queues per player or a queue that follows a person need a queue id that clients can see. That is an extra field and commands of their own then; old clients do not break.

Not chosen:

| Option | Why not |
|---|---|
| Show the random id to clients | Breaks Home Assistant's crossfade and autoplay switches and its diagnostics, the python client's lookup by player id and seven places in the frontend; needs ordered releases of models, client, integration and frontend, and a breaking-change note. |
| The player's id on the queue object, the internal id in a second field | About 640 reads of `queue_id` and `source_id` in the server would each need a choice, and a move would rewrite every item. |
| No new id: a queue keeps the id of the player it was made for | After a move queue "kitchen" plays on player "living room". A missed spot then acts on another real queue instead of failing. |

### Taking the leader out of a group

Added after a report from the group panel: someone unchecked the selected leader of a playing group of two, expected the speaker to leave and the music to play on, got the question and chose "Stop and ungroup", which stops the whole group.

**Today:**
- One rule decides, `_hands_over_leadership` (`players/grouping_plan.py:1782`). A leader that is removed from its own group hands its queue to a remaining member only when that queue is its own and not idle (`queue.state != PlaybackState.IDLE`, `:1812`). Otherwise the whole group is dissolved and the leader stopped (`stop_after`, `:1565`), and the queue stays on the leader, items and all.
- The hand-over is `_transfer_ad_hoc_leadership` (`players/group_commands.py:373`): the server elects the new leader (`elect_ad_hoc_leader`, `grouping_plan.py:616`), copies the queue with `transfer_queue`, regroups the others and resumes when it was playing. `transfer_queue` refuses a queue without items (`QueueEmpty`, `player_queues/controller.py:1581`).
- Every way of leaving runs through that one rule. The member list in the apps uses `players/cmd/set_members`, which has an API entry of its own (`_api_cmd_set_members`, `group_commands.py:316`). Power off (`power.py:473`), a device that reports itself off (`group_commands.py:297`), an external source that takes over the leader (`audio_sources.py:235`) and Home Assistant's unjoin all use `cmd_ungroup`, which the planner turns into the same member change (`grouping_plan.py:1626`).
- The web frontend asked "Keep playing / Stop and ungroup" when the leader was unchecked or powered off while its queue was not idle; "Stop and ungroup" removed every member. Since music-assistant/frontend#3666 it does not ask: the leader leaves or goes off, and `followPlaybackTransfer` (`src/helpers/player_group_playback.ts`) finds the new leader by looking for the moved `queue_item_id` in `api.queues[<player id>]` of each member.

**Decided (2026-12-16):**
1. When the leader is taken out of its group on request, a stopped queue that holds items goes to the remaining speakers too, not only a playing or paused one.
2. That holds for taking it out on request only: unchecking it in the member list. Power off, a device that reports itself off, an external source that takes over the leader and Home Assistant's unjoin keep today's rule. Otherwise an automation that switches everything off at night leaves the queue on another speaker.
3. The question goes away for taking a speaker out: the speaker leaves, the others keep the music, the selection follows.
4. This is built as part of this plan, not as a separate server fix.

**Where it lands: step 3.** The hand-over becomes the swap of that step, and the wider rule is added in the same place. As with a move, the group's queue replaces the new leader's own queue (decision 5). With a stopped queue that now also happens while nothing plays.

**Decided (2026-12-17):**
5. "On request" lives in the server: `_api_cmd_set_members` tells the planner that the removal was asked for, and `_hands_over_leadership` then also hands over a stopped queue with items. Electing and regrouping stay in one place, and the mobile app and other clients behave the same.
6. A leader with an empty queue that is taken out on request: the remaining speakers stay grouped under a new leader.
7. The question goes for powering off the leader in the app as well. The music stays with the speakers that remain, as it already does when the speaker is switched off at the device or by an automation.
8. The queue of the speaker that left is empty afterwards, as it is today after a hand-over (decision 5).

**Clients:**
- *Web frontend:* since music-assistant/frontend#3663 it selects the first remaining speaker at once when the selected speaker is unchecked, and corrects to the speaker that got the queue when the server elected another one. That needed no server change and fits this plan. Its lookup under the player id keeps working, because a queue stays under its player's id on the wire. The question is gone since music-assistant/frontend#3666.
- *Mobile app and other clients:* anything that removes members through `players/cmd/set_members` gets the same behaviour without a change.

### The 14 design decisions

All decided on 2026-12-17, most by taking the recommendation. A step's plan reports it when the code forces something else.

| # | Question | Decided | Step |
|---|---|---|---|
| 1 | Which queue does a player get, and what happens to it when the player is disabled, removed or merged? | Every player gets one queue at registration, and the queue is deleted with it. | 2–3 |
| 2 | The `source_list` entry of the queue, and the `active_source` fallback | They stay the player's id, for good: the wire keeps player ids. | 2 |
| 3 | A detached queue's state | A queue is never detached (follows from 5). | 3 |
| 4 | Permissions and the websocket filter for restricted users | By the player the queue is attached to. The filter compares the id as it goes out, which is the player's. | 2 |
| 5 | Transfer: what happens to the target's own queue? | It is thrown away, as today. Built as a swap of the two bindings plus clearing the queue that lands on the source, so "one player, one queue" holds at all times. | 3 |
| 6 | Should `select_source(<queue id>)` become an attach? | Yes: it already means "this player plays that queue" (`audio_sources.py:744-746`). | 3 |
| 7 | Queue fields that depend on the device (`crossfade_available`, `flow_mode`, volume normalisation) | Recomputed on attach; volume normalisation stays a queue setting for now. Queue settings stay with the player. | 3 |
| 8 | Sleep timer: player or queue? | Player: it is about a room going quiet. | 3 |
| 9 | The API resolver treats queue ids as player ids | The server keeps accepting a player id where a queue is asked for, and resolves it to the queue attached to that player. Internal code stays strict. A queue id must not collide with a player id, and must not contain `:` (the queue's item URIs are split on it) or `/` (it is a segment of the stream routes). | 1–2 |
| 10 | Live sessions pass the player id as `queue_id` (`live_sources.py:500, 785`) | A field of their own. | 2 |
| 11 | The Snapcast control script sends `players/cmd/*` with the queue id | Its socket is a channel inside the server. Whether the script gets the player id at stream start or uses queue commands only is settled in the plan of step 2. | 2 |
| 12 | Play history per queue or per player | Per player: "what played in the kitchen". Old rows already hold player ids, so no migration of `media_progress`/`play_history`. | 2 |
| 13 | Plex Connect: does its queue sync follow the player or the queue? | The player: its Plex client belongs to an MA player. | 2 |
| 14 | Models: `PlayerQueue.player_id` and a queue-removed event | Not needed: the id on the wire is the player's, and `PLAYER_REMOVED` already drops the queue in every client. | – |

### Sizes (server sites from the recount; the rest from the audit, ±10%)

| What | Size |
|---|---|
| Server sites, mechanical | 154 |
| Server sites needing a design decision | 51 sites, 14 decisions; 22 of them go through the binding in step 1 |
| Server sites with a runtime risk | 19 |
| Tests using one literal for both ids | 30 files, ~360 functions |
| Tests passing a player-id variable as queue id | 26 files, 61 sites |
| Stored data | 2 cache rows per queue; config node `player_queues/<player_id>`; `queue_id` column in `media_progress` and `play_history` |
| Server sites at the API edge (step 2, from the sweep) | about 25, plus 4 model hooks |

### Runtime risks

| Risk | First matters in |
|---|---|
| Locks keyed by the queue id as if it were a player id (`get_group_and_player_lock(queue_id)` in `helpers.py`, `stream_end.py`, `stream_slots.py`, `playback_tracker.py`; `stream_feeder.py:255`; `controller.py:1565`). A missed site locks nothing and races silently. | Step 2 |
| Fake-pause state and `active_mass_source` live on the player but are looked up by queue id (`controller.py:2715, 3053`). | Step 2 |
| Ids captured before an await act on the old player after a re-attach: `players/helpers.py:206`, the pause watch holding a `Player` (`controller.py:3210-3224`), the 1 s timer in `stream_feeder.py`, the Sendspin `autostart_queue_id` (`sources.py`), the deferred Sonos and WiiM lock tasks. | Step 3 |
| Shared streams look up their owning player from `media.source_id` (`streams/controller.py:765, 1259`). | Step 2 |
| The `session_id` re-check only catches a move that starts a new session. A seamless move keeps the session, so queue actions need serialising by the queue itself or by the player lock re-resolved after each await. | Step 4 |

### Client impact

With the player's id on the wire, no client has to change for the ids.

| Client | Change |
|---|---|
| Web frontend | None for the ids. The leader question is removed (music-assistant/frontend#3666); in step 3 the selection also follows a stopped queue. |
| Mobile app, desktop app, tvOS | None |
| Home Assistant | None |
| Python client | None |
| Models | One additive release: the export hook of step 2 |
| In-repo: Snapcast control script, Plex Connect | See decisions 11 and 13 |

### Out of scope

- Keeping the target's own queue on a move (dropped 2026-12-17; a small change later, because a move is a swap).
- A UI to browse or restore parked queues: there are none.
- The streaming usage-policy guards in the repo's CLAUDE.md: this plan does not touch them.
