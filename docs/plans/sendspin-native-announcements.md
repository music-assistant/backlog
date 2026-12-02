# Sendspin: announcements mixed into the music

Status: decided with the maintainer on 2026-12-02; no epic, built from the session. Owner: Marcel van der Veldt. This is the technical companion of the work, written so it can be fed to an agent for implementation.

Line references were checked on server `dev` of 2026-12-01 against aiosendspin 11.0.0; server `dev` pins aiosendspin 12.0.0 since, so re-locate them before relying on one.

Paths are relative to the MA server worktree unless prefixed `aiosendspin:` (11.0.0, `aiosendspin/server/…`), `cpp:` (sendspin-cpp `origin/main`) or `spec`.

## 1. Problem

A Sendspin speaker has no announcement path of its own. ESPHome speakers get one through a detour: MA asks Home Assistant to play the clip on the device's HA entity (`providers/sendspin/player.py:1617-1660`, entity lookup `provider.py:1734-1771`). That needs HA, only works for ESPHome, and cannot set a volume: as soon as an announcement volume is wanted the core leaves the relay and stops/restarts the music instead (`controllers/players/announcements.py:376-394, 477-480`). Every other Sendspin client always gets stop-play-resume.

## 2. Proposed solution

While a Sendspin speaker plays music, MA mixes the announcement into the music stream itself: the music drops to the background, the clip plays on top at the announcement volume, the music comes back. Nothing stops, a group stays in sync, and it works for every Sendspin client without Home Assistant. An idle speaker simply plays the clip as a normal stream, as today.

## 3. Technical design

**Where the mix happens: MA provider, on the session PCM, before DSP.** The session already keeps the raw PCM of everything committed, from 1 s in the past up to ~30 s ahead (`playback.py:1507-1527`, `_HISTORY_KEEP_PAST_US` `:117`, `_PRODUCER_BUFFER_LIMIT_US` `:94`), and owns the per-member DSP chains (`:1462-1500`). aiosendspin only has to cut; it needs no mixer.

* One overlay per session, keyed on the session timeline: `[cut, cut + lead-in + clip + tail]`. Every chunk going to commit passes through it (duck gain ramp + add clip). Applied at one point, so audio re-produced by a next-item replacement (`_cut_items_from`, `playback.py:1232-1279`) is mixed again without special handling; crossfades are already baked into the PCM.
* Cut: `push_stream.clear_from(cut_us)`, then pop history chunks from the cut on and put them back in front of the pending queue — the same mechanics `_cut_items_from` uses (`:1260-1277`), without cancelling the producer. DSP members: `_restart_member_pipelines` (`:2232`) and re-feed.
* Clip: the shared `AnnouncementRender.get_stream(session_pcm_format)` (`controllers/streams/announcements.py:97-115`), wrapped in the AirPlay values: 0.5 s lead-in, 1.0 s tail, -18 dB duck (`providers/airplay/constants.py:323-335`).

**Cut timing / latency.** aiosendspin refuses a cut closer than `max(max(min_buffer, required_lead) + output_delay, send-ahead floor)` (`aiosendspin: push_stream.py:3538-3546`). sendspin-cpp reports `min_buffer_ms` 500 (`cpp: include/sendspin/config.h:489`); its pipeline lead value is unverified. MA picks `cut = now + largest role lead + 300 ms margin` (AirPlay's `AIRPLAY_ANNOUNCE_AT_MARGIN_MS`, `constants.py:315`), snapped to a history chunk start. Expected: duck audible ~1 s after the call, clip ~1.5 s (estimate, unmeasured).
* Live sources (radio, line-in, Spotify Connect) only have about the min buffer committed, so there is nothing at or after the cut to clear, and `clear_from` returns False. Then the overlay simply starts at the next commit, without a clear (Marcel, 2026-12-02).

**Volume.** Same as AirPlay (`airplay/announce.py`, `_volume_around_clip`): raise through `mass.players.cmd_volume_set` 200 ms into the lead-in, restore 500 ms after the clip's end, restore in `finally`.
* Timing per member: a client plays audio `output_delay_ms` (0-5000) before its timestamp (spec, player role), and applies a volume command when it arrives. So the command for audio stamp T goes out at `T - output_delay` of that member. Without this, a member with a 5 s delay would hear the clip at the old volume and the music after it at the raised one.
* Duck compensation with the spec's volume curve, `amplitude = (volume / 100)^1.5` (player role): the music under the clip is scaled by `(v_before / v_announce)^1.5` on top of the duck, so it keeps the duck level while the clip plays at the announcement level (AirPlay does the same with its dB scale, `_member_duck_db`). One mix serves the whole session, so in a group the member with the smallest change sets the factor: no member hears the music below the duck level.

**What the provider reports.**
* `PLAY_ANNOUNCEMENT` only while the session plays live audio (AirPlay pattern, `airplay/player.py:401-406`); idle falls to the core builtin path, which applies the volume.
* `announcement_features`: `SUPPORTS_VOLUME`, `APPLIES_VOLUME`, `COORDINATES_START` (`models/player_protocol.py:90-110`). With server#8386 the default volume strategy follows automatically (`announcements.py:237-247`).
* The queue is not held during a mix, so the held-metadata logic (`player.py:2206-2260, 2664-2695`) stays builtin-only.

**Whole group vs single member.**
* Group player handle: the core fans out one call per member when all report `COORDINATES_START` on one provider (`announcements.py:1059-1085`, `288-298`). The first call creates the session overlay, sibling calls attach to it (keyed on group entity + `render.key`) and only bump their own volume. This is AirPlay's plan registry (`airplay/announce.py:336-380, 398-407`); move it and the clip-wrap/volume helpers to a shared helper rather than copy. One mix in session PCM = sample-synced on MAIN and every DSP channel.
* Solo player: a session of one, same path.
* One member of a multi-member session: `clear_from` cuts every role (`aiosendspin: push_stream.py:3496-3546`). Needs a per-role cut (section 4). The member then gets a private channel carrying music + clip — MA already gives members their own channel and catches them up from history (`playback.py:1846-1877`, `1660-1757`) — and returns to MAIN after the tail. Until then this case keeps today's route.

**Completion and cancel.** `play_announcement` returns when the server clock passes the overlay end (exact, no duration guess as in `providers/hass/__init__.py:810-813`). Stop, seek, new `play_media` and a pause that ends the stream cancel the overlay future; the call returns and the volume is restored.

**HA relay: keep as fallback, remove later.** Route inside `SendspinPlayer.play_announcement`: native mix when possible, else the relay when an HA entity is known, else not offered. The relay stays for (a) ESPHome firmware without timestamped clear and (b) single-member-of-group until the per-role cut exists. Detection: aiosendspin cannot tell (`supports_timestamped_clear()` is always True, `aiosendspin: roles/player/v1.py:433`), and the spec defines no flag (#336: "fails softly"). Use a code deny-list of known client versions without it: ESPHome firmware < 2026.12 → relay; sendspin-cli and the mobile app versions without it → no native mix (builtin path); pre-1.0 wire clients (`helpers.py:148`) → no native mix. Everything else gets the timed clear: the worst case on a client that ignores it is a couple of seconds of lost audio (Marcel, 2026-12-02). Identification goes through the hello `device_info` (`product_name`, `manufacturer`, `software_version`).

## 4. Asks to other teams

* **aiosendspin (Maxim):** `clear_from(timestamp_us, roles=…)` or equivalent: cut one role and resume it on another channel at that timestamp. The parts exist: `on_role_format_changed(role, resume_at_us=)` (`push_stream.py:2379`) and `prepare_historical_audio(start_time_us=)` (`:1233`). Optional: a public "earliest possible cut" helper so MA does not rebuild the lead rule.
* **Spec:** nothing required. Do not block #126.
* **ESPHome:** 2026.12 (sendspin-cpp 0.10.0) is the first firmware with a clean cut; ship date unverified. Ask whether 0.10.x can be backported to 2026.11.x; not a blocker.

## 5. Measurements before building

1. **Re-encode cost per cut.** Offline script: aiosendspin `PushStream` + fake FLAC and Opus clients, commit 30 s, `clear_from`, recommit; time to first resent chunk and total CPU. Run on the Mac and on a Pi 4-class host. Note: commits are per 100 ms chunk (`_PRODUCER_SLICE_US`, `playback.py:90`), so only the first chunks are time-critical.
2. **Device behaviour at the cut.** ESPHome dev (0.10.0) speaker + line-in recording: cut a steady tone at a chunk boundary and resend identical audio; look for gap/click, and for the refill burst causing underruns. Repeat on 2026.11.1 to document the dropout.
3. **DSP click.** Same test with EQ enabled: pipeline restart at the cut resets filter state. If audible, pre-roll the restarted ffmpeg with the 1 s history before the cut (as join catch-up does, `playback.py:114-117`).
4. **Real latency** call → duck → clip, solo and group of three.

Go/no-go: 1 and 2 decide the approach; 3 only decides the pre-roll.

## 6. PR sequence

1. **server** (maintenance): shared announce helpers out of `airplay/announce.py` (plan registry, clip wrap constants, volume-around-clip). No behaviour change.
2. **server** (enhancement): session overlay + native mix for solo players and group handles; relay becomes the fallback route. Updates `providers/sendspin/README.md`.
3. **aiosendspin**: per-role cut; release.
4. **server**: single member of a group via private channel; bump aiosendspin.
5. **server**: remove the relay and the HA announce-entity matching once the firmware floor is acceptable.

Not blocked long-term: spec #126 (second server announcing, client-local ducking, ducking non-Sendspin audio on the device). The routing in step 2 is the single place to prefer an `announcement@v1` role later. Issue #367 (group duck command) is unrelated to this path.

## 7. Decisions (Marcel agreed 2026-12-02, with the changes above)

1. Keep the HA relay as fallback until ESPHome 2026.12 is common, or remove it in PR 2? **Decided: keep, remove in PR 5.**
2. Old ESPHome firmware: relay (ducks, no volume) or native mix with an audible dropout? **Decided: relay.**
3. Single member of a group before the aiosendspin API lands: today's route, or a whole-group cut with a private channel (re-encodes everyone)? **Decided: today's route; no throwaway.**
4. Unknown non-ESPHome clients: assume timestamped clear works? **Decided: yes; a deny-list in code of known versions without it (ESPHome < 2026.12, and sendspin-cli and mobile app versions where known).**
5. Duck compensation for the volume bump? **Decided: yes, with the spec curve `(volume/100)^1.5`.**
6. Ask Maxim for a generic mixer in aiosendspin instead of the MA overlay? **Decided: no; MA owns the raw PCM and DSP.**
