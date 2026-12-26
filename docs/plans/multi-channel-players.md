# Multi-channel players: speakers that belong together are one player

Status: decided with the maintainer on 2026-11-17; phase 2 decided on 2026-11-18. Epic: #484. Owner: Marcel van der Veldt. This
is the technical companion of the epic on the project board, written so it can be fed to an agent.

Delivered: phase 1 with the delivered sets of every brand below (#485 to #491), 2a the stereo pair
of Sendspin speakers with the spec fold-in (#492), 2b the subwoofer (#493) and the docs (#495).
2c, multi-channel audio, is a story of its own (#494) with its own plan
([multi-channel-audio.md](multi-channel-audio.md)); it added the sets from 3.0 to 7.1. What is
still open is listed under [Still open](#still-open).

This document describes what is built, checked on server `dev` at `5074526f9` (2026-12-21), which
pins `music-assistant-models==1.1.270` and has API schema version 135. What the audio plan changed
in phase 2 was checked at `e3a10f63d` (2026-12-26). Paths are relative to `music_assistant/` in the
server unless they name another repository. The design as built is documented in the server itself:
- `controllers/players/README.md` ("Player Types and Protocol Roles") and
  `controllers/players/SCENARIOS.md` (APPEAR-10, AWAY-35, RESTART-9, SET-1 to SET-5, GROUP-62 to
  GROUP-64, VOLUME-6);
- `providers/sendspin/README.md`, section "Multi-channel players";
- `providers/airplay/README.md`, section "Home Theater Sets";
- `providers/wiim/README.md`, section "Stereo Pairs";
- `DEVELOPMENT.md` (repository root), the player provider contract for a set.

The user docs are on music-assistant.io: "Create a Stereo Pair" in `faq/how-to`, "Stereo Pairs"
on the Sendspin page, "HomePods and Apple TVs" on the AirPlay page, and the WiiM page
(music-assistant/music-assistant.io#1254, #1257, #1266, #1282, #1285).

## Problem

Music Assistant cannot say "these speakers are one speaker".

- AirPlay registers every device as its own player. The two HomePods of a stereo pair are two
  players, and so are the HomePods an Apple TV uses as its speakers. An Apple TV in that setup
  stays silent (music-assistant/support#7021): it never passes a stream of ours on to its
  speakers, so the sender has to feed them.
- Sonos shows a stereo pair or a home theater set as one player, but nothing marks it as a set.
- Chromecast has a type of its own for a speaker pair, `PlayerType.STEREO_PAIR`, which no other
  provider uses.
- WiiM shows a pair made in its app as two players (music-assistant/support#6427).
- Two separate speakers become a stereo pair only through a sync group with a left or right
  setting per member. A group player cannot be a member of another group, and the members stay in
  every list (music-assistant/support#6126, music-assistant/support#6956).

## Concept

A **multi-channel player** is one player made of several speakers. It is played, grouped and
controlled as one whole in the interface, in Home Assistant and in groups. Its speakers are not
players of their own and there is no general option to show them next to it. Where a kind of set
needs a choice, that is a player option of that set.

A set comes to exist in one of two ways:

- **Delivered.** The provider knows the set and registers one protocol for it. AirPlay, Sonos,
  Chromecast, WiiM and Raumfeld do this. The core only sees the type and the layout.
- **Composed.** The user builds a set from Sendspin speakers and gives each a channel. The
  Sendspin provider then delivers it as one protocol, so the core sees it as a delivered set
  too.

## Decisions (2026-11-17)

1. `PlayerType.MULTI_CHANNEL` (`multi_channel`) replaces `STEREO_PAIR`. The layout (stereo, 2.1,
   5.1) is a property of the player, not a type. `STEREO_PAIR` stays in the enum for old data and
   is no longer sent.
2. AirPlay delivers its sets itself, like Sonos and Chromecast: one protocol per set, the speakers
   managed inside the provider. No sync group, no core flag for it.
3. Composing lives in the provider of the protocol, and only Sendspin does it: the set is one
   Sendspin protocol, built on new fields of the Sendspin spec. Decided on 2026-11-18 (see
   [Phase 2](#phase-2-composed-sets)); this replaces the builtin provider of 2026-11-17.
   Confirmed on 2026-12-22: other players do not get composing.
4. A delivered set continues on one existing player: the Apple TV for a home theater set, one
   speaker of a pair (its primary or leader). Its id, Home Assistant entity, queue and settings
   stay. The players of the other speakers are removed, with their settings, and return as new
   players when the set is taken apart.
5. Phase 1 is the general support and the delivered sets. Phase 2a composes a stereo pair, 2b
   adds a subwoofer (2.1, 1.1), 2c is multi-channel audio in the core and in composed players,
   a story of its own (#494). Nothing chosen for phase 1, 2a or 2b may rule out 2c.
6. The speakers of an AirPlay set each get the full stereo stream: a HomePod of a pair plays its
   own channel by itself.
7. music-assistant/server#7174 is not merged (closed). Its research of the AirPlay records is the
   base of the AirPlay sets, but its code is not used: it reads `gid`, `pgid` and `igl`, which
   change during every session. An AirPlay set plays on all of its speakers or not at all (see
   [AirPlay](#airplay-an-apple-tv-with-homepods-486)).

## Phase 1: general support (#485)

**models** (music-assistant/models#479, released in 1.1.243)
- `PlayerType.MULTI_CHANNEL = "multi_channel"`.
- `Player.channel_layout`, optional, with the enum `ChannelLayout`: the number of full-range
  speakers and of subwoofers of the set in home theater notation (`1.1`, `2.1`, `3.0`, `3.1`,
  `4.0`, `4.1`, `5.0`, `5.1`, `7.1`), and `stereo` for a set of two speakers. An unknown value
  falls back the way the other enums do. Empty for a player that is no set, or whose layout its
  provider cannot tell.
- A new field on the models `Player` needs its property on the server's `Player` in the same
  step (`tests/models/test_player_final_values.py` checks every field), so the server change
  carries the models pin.

**server** (music-assistant/server#7862)
- `PlayerProtocol` reports the layout. The player publishes the layout of its own protocol, as it
  does for the type. It is part of the protocol inputs, the state inputs and the state
  fingerprint, or a change of the layout alone is never published. While the own protocol is
  away the layout is empty: it is not stored.
- The type takes the place of `STEREO_PAIR` in four lists: `helpers/config_entries.py`
  (playback targets), `controllers/players/constants.py` (ungroup on power off),
  `helpers/player.py` (icon) and `providers/sendspin/player.py` (line-in targets).
- Not by type: the MAC lookup at attach (`controllers/players/lifecycle.py`) is skipped for a
  group player only. A set that rides on the protocol of a real device (an Apple TV, a Sonos
  primary, a WiiM leader) keeps its MAC and with it the matching of that device's other
  protocols. A Cast group reports no address, so nothing is looked up for it. The type entry in
  `controllers/config/players.py` had no effect and is gone.
- Old values: `Player.reported_type` reads a `stereo_pair` as `multi_channel`, next to the rule
  that turns `PROTOCOL` into `PLAYER`. The config listing of a player that is not live reads the
  stored record, so a one-time migration step rewrites a stored `stereo_pair`.
- A group player has no level of its own; every other leader counts with its own level in the
  group volume. The two branches that decide it (`controllers/players/volume.py`,
  `models/player_state.py`) test for the group player.
- The API schema version was raised with the type, as the shared model changed shape.
- The README and SCENARIOS of the players controller describe the type (APPEAR-10, RESTART-9,
  VOLUME-6).

**Clients** (none breaks on a type it does not know)
- Home Assistant: `PlayerType._missing_` gives `UNKNOWN`. The integration only branches on `GROUP`
  (volume) and exposes the type as the attribute `mass_player_type`. The released version
  (2026.12.3) pins `music-assistant-client==1.8.1` with models 1.1.242, so there it reads
  `unknown`. Its `dev` branch pins client 1.10.0 with models 1.1.259, which knows
  `multi_channel`. A player option becomes a switch only when its key is on the integration's
  allow-list (`PLAYER_OPTIONS_SWITCH` in `switch.py`).
- The frontend ships with the server (music-assistant/frontend#3221): the label "Multi-channel"
  with the layout ("Stereo pair", "5.1") on the settings page, the type filter on the players page,
  and the grouped icon for a multi-channel player that leads a group.
- The mobile app maps an unknown type to a plain player (`PlayerFactory.kt`), the tvOS app decodes
  it to `.unknown` and lists it. Neither app was changed.

## Phase 1: the other speakers of a set

A speaker that goes up in a set may have been a player before: it was set up before the upgrade,
or it was bonded while the server runs. Its provider no longer registers it, but its player stays.

Measured on Sonos (a stereo pair taken apart and bonded again, a server on `dev` and one on a
nightly build):
- The player of the bonded speaker stays listed and reads available: its connection stays up,
  although the speaker cannot play on its own.
- `players.remove_protocol` removes a player only when no other protocol record of it is left,
  and nearly every speaker also has an AirPlay record.
- A removal by the user lets every provider of that player look again, which replays the
  announcements the server still holds: the AirPlay provider set the speaker up again within 20
  seconds, from a record the speaker no longer sent. That lasted until the record expired,
  about an hour and a half later.

So the players controller has one rule for all brands: the provider of a set reports its other
speakers, and the core removes their players (music-assistant/server#7892). AirPlay, Sonos and
WiiM call it. It is described in the players controller README, in SCENARIOS (SET-1 to SET-5) and
for provider authors in `DEVELOPMENT.md` (music-assistant/server#7983).

`await mass.players.remove_absorbed_players(protocol_id, absorbed_protocol_ids)`
(`controllers/players/lifecycle.py`, a method of the controller, not an API command)

- `protocol_id` is the protocol that delivers the set. `absorbed_protocol_ids` holds the
  provider's own protocol ids of the other speakers of that set. The provider calls it when the
  protocol is set up and whenever the set changes. Calling it again is free: a speaker whose
  player is already gone is skipped.
- For each id that has a stored record with a player, that player is removed for good, as when
  the user removes it: its protocols, settings, DSP, saved queue and group memberships. Its
  providers are not asked to look again, which is what brought the speaker back in the
  measurement above.
- Skipped: an id without a record, an id of another provider than the set's protocol, the set's
  own player, a group, and a player that is being removed already.
- Nothing happens at all while the server shuts down (a list built while a provider's connections
  go down must not delete players), or when the set's own protocol has no stored record.
- Nothing is stored and nothing is hidden. A speaker that leaves its set is found by normal
  discovery and is a new player.
- It cannot be undone, so the provider must be sure: the set itself names the speaker as one of
  its speakers at that moment, never a speaker that is silent, a timeout or an incomplete list.
  It names only its own protocol ids, and it registers no protocol of its own for a speaker
  while its set names it.
- Accepted: a protocol of another provider that still finds the speaker gets a new, visible
  player, which the user removes. Bonding speakers while the server runs is a one-time setup
  step, so no list of devices to keep out and no waiting time are built for it.

What follows from it:
- A speaker that plays its own queue at that moment is stopped, and one that sits in a group
  leaves it, as on any removal. No power off goes out.
- What a plugin keeps per player goes as for any removal.
- Home Assistant drops the device of the speaker.

## Phase 1: delivered sets

### AirPlay: an Apple TV with HomePods (#486)

Measured on an Apple TV 4K (tvOS 27.2) with a HomePod mini (OS 27.2) as its speaker:
- Through the Apple TV the HomePod stays silent whatever is sent (realtime, buffered, relay
  keys). A stream straight to the HomePod plays, also in one session with the Apple TV.
- An Apple TV session opened before the HomePod session is reset by the Apple TV when the HomePod
  session comes up; HomePod first and the Apple TV afterwards, both stay.
- The set shows in `_airplay._tcp`: the Apple TV carries `psgid`, `psgsz`, `psgtp=1`, `pgmid=0`
  and `gpn` (the room name); its speaker the same `psgid`, `pgid` equal to it, and `pgmid` above
  zero. An Apple TV without such speakers carries none of these keys.

As built (music-assistant/server#7932, #7936, #7950, #7977; `parse_set_membership()` in
`providers/airplay/helpers.py`):
- The set is read only from keys that stay the same whoever plays: `psgid`, `psgtp=1`, `pgmid`,
  `psgsz`, and `gpn` as the room name. `gid`, `pgid` and `igl` change with every session.
- The player of the Apple TV plays the room under the room name. It reports `MULTI_CHANNEL` with
  the layout `stereo` only when its speakers are a HomePod pair; with one HomePod it keeps the type
  of a plain player and has no layout.
- A HomePod of a set is an `AirPlaySpeaker` (`providers/airplay/speaker.py`): never registered,
  it plays with the settings, password and volume of its set and stores nothing itself. AirPlay
  sets up every advertised device it does not hold, so this keeps a flapping record from costing
  a player.
- The HomePods start the session; the Apple TV joins after them as a late joiner, in the
  background, fed silence and sent no volume. It shows what plays and its remote controls the
  music. A failing Apple TV never stops the HomePods. The volume of the set is the one of its
  HomePods, followed and set over a control connection (MRP) to one of them.
- The player keeps the power control of the Apple TV, and playing wakes it, which needs the Apple
  TV to be paired. Player option "Play on HomePods only" (`homepods_only`, off by default) leaves
  the Apple TV out: no session, no wake, no power control, no pairing. The setup of an Apple TV
  that is not paired offers it.
- A set plays on all of its speakers or not at all: a HomePod whose stream ends stops the set, or
  takes it out of its group. A HomePod that was away when the set started joins once it is there.
- The old player of a HomePod is removed with `remove_absorbed_players` once the current records
  of the Apple TV and the HomePod name each other. A HomePod that advertises without the set is
  a new player. While the player of the Apple TV is disabled, its HomePods are players of their
  own; without the Apple TV on the network, the set is unavailable.
- In a Sendspin group the bridge of the set feeds the HomePods and the Apple TV joins after them.
- The Apple TV in standby, the start order, pause, seek and next were measured first; the set was
  checked on real devices (#486).

### AirPlay: a HomePod stereo pair (#491)

Built in music-assistant/server#7937 and checked on a real pair with HomePod software 27.2 and
27.2.1:
- Both HomePods carry the id of the pair, `tsid`. Their records tell no roles: while nobody plays
  to the pair, `gid` has the idle form `<tsid>+<digit>+<id>`, the same on both HomePods once the
  pair settled; during a session it is the id of that session.
- The protocol of one HomePod carries the pair, as a multi-channel player with the layout
  `stereo` named after the room; the other is its `AirPlaySpeaker`. Both get the full stereo
  stream. Which HomePod carries the pair is decided once and kept in memory: the one whose stored
  player is the multi-channel room; else, with both records seen, the only one that has a stored
  player; else the one with the lowest protocol id.
- The old player of the other HomePod is removed with `remove_absorbed_players` only when both
  current records are in the idle pair form, and never when that player is a multi-channel room.
- The HomePods of a pair that belongs to an Apple TV carry both `psgid` and `tsid`: the Apple TV
  set wins.

### Sonos (#487)

- The primary (music-assistant/server#7863) reports `MULTI_CHANNEL` and the layout
  while its zone has more than one speaker, from what the speaker already reports:
  `has_subwoofer`, `has_surrounds` and `is_stereo_pair` of aiosonos, the home theater capability
  of the device and the Amp model.
- Layout: the front counts 1 for a single speaker, 2 for a stereo pair or an Amp, 3 for a
  soundbar; surrounds add 2; a sub adds ".1". A pair is `stereo`, a soundbar with a sub and
  surrounds `5.1`, an Amp with surrounds `4.0`. A speaker, soundbar or Amp alone is no set.
- The provider registers only the primary: a device without the playback capability is skipped
  at discovery and on the path that adds a speaker by IP address.
- Confirmed on real speakers: two stereo pairs (`stereo`), a Beam with two surrounds (`5.0`),
  and a pair taken apart and bonded again in a running server (a plain player within 7 seconds,
  a set again within 10).
- What the speakers report: a pair has two zone members with the channel maps `LF,LF` and
  `RF,RF`, a soundbar with surrounds `LF,RF`, `LR` and `RR`, a speaker alone one member with an
  empty map. The ids of the zone members are the ids the provider uses as protocol ids.
- The primary reports the other speakers of its zone with `remove_absorbed_players`, from
  `bonded_player_ids` of aiosonos 0.4.0 (music-assistant/server#7897). That also removes such
  players left from before the upgrade.
- Sonos S1 is not built. SoCo's public `channel` is never cleared when a pair is taken apart, so
  S1 cannot follow a pair. It stays as it is until someone asks.

### Chromecast (#488)

- A multichannel group (music-assistant/server#7862) is one protocol that reports
  `MULTI_CHANNEL` with the layout `stereo`, with its members cleared. Its children are never
  registered. A child that slipped past discovery and is identified later is removed by the
  provider itself with `mass.players.remove_protocol` (`providers/chromecast/provider.py`
  `_recheck_multichannel_child`), not with `remove_absorbed_players`: its Cast protocol goes, and
  its player only when no other protocol of it is left.
- A device only says whether a group is a multichannel group (`eureka_info`, read in
  `providers/chromecast/helpers.py`), not which speakers it has or which channel each plays, and
  only left and right pairs are known to exist. The layout stays `stereo`.

### WiiM (#489)

- Found with the answers of the speakers in music-assistant/support discussion 6427: the leader
  of a pair made in the WiiM Home app reports `group_type` 2, which the library does not pass on,
  and lists its other speaker in its slave list, which the provider reads.
- As built (music-assistant/server#7988, `providers/wiim/helpers.py`): the slave list gives the
  speaker of the set a `group_channel` above zero while the pair plays alone, and the left or right
  `channel` while the pair is part of a larger WiiM group. The provider keeps the set per leader in
  the persistent cache, so it is still known after a restart while the pair is grouped. One such
  slave gives `stereo`, anything else `unknown`.
- The leader is the multi-channel player. The speaker of its set is kept out of discovery, the
  group members and the players to group with, and its old player is removed with
  `remove_absorbed_players`. A slave only knows the id of its leader, so a follower whose leader
  was not read yet is looked at again after 30 seconds.
- A pair can only lead a group: the speakers take the pair apart when its leader joins another
  speaker, and no command is known that makes it again. That join is refused before any speaker is
  touched, with the reason shown in the interface (music-assistant/server#8140, #8203). In a sync
  group the pair has to be the first member. A sync group that could not be formed forgets the
  leader it tried (music-assistant/server#8206).
- Confirmed by the reporter of support discussion 6427 on nightly builds (#489).

### Raumfeld and other brands (#490)

- Raumfeld shows a room with several speakers as one player. A room with more than one speaker
  reports `MULTI_CHANNEL` with the layout `stereo`, and a room with one speaker stays a plain
  player; the type follows the room when a speaker is added or taken out in the Raumfeld app.
  Raumfeld has no left, right or subwoofer roles between devices, so the layout is always
  `stereo` (music-assistant/server#7906, by the maintainer of that provider, checked on a real
  set; `providers/raumfeld/helpers.py` `room_player_type`).
- A provider comes in when it can tell from data it already holds, without extra requests, and
  someone can confirm it on a real set. Otherwise it waits for a request. Checked on 2026-11-17,
  none of these comes in yet:

| Brand | What Music Assistant shows for a set | What the provider can tell |
|---|---|---|
| Bluesound | one player per speaker | which speakers form a fixed group and its leader (`zone`, `zone_leader`, `zone_follower` of pyblu, read on every poll), not their channels. First in line when someone reports such a set |
| HEOS | one player per entry of the device list | nothing: the library has no field for a pair |
| MusicCast | one player per speaker | only that a device can pair, not that it is paired |
| Bose SoundTouch | one player per speaker | nothing without an extra request |
| Samsung | one player per speaker | the device sends its channel, the library drops it |
| Yandex Station | one player per speaker | nothing |
| Alexa | one player per device entry | the members of an entry, not whether it is a pair or a multiroom group |

## Phase 2: composed sets

Decided with the maintainer on 2026-11-18. This replaces the model of 2026-11-17, a builtin
provider whose set kept the players of its speakers, hidden or "absorbed". Built in
music-assistant/models#486 (released in 1.1.247), music-assistant/server#7954, #7999, #8000, #8447,
#8457 and #8458, and music-assistant/frontend#3247, #3253 and #3286. The Sendspin provider README,
section "Multi-channel players", has the full rules.

**Why in the protocol provider, and why only Sendspin**
- A channel per speaker needs a protocol where Music Assistant sends every speaker of a session a
  stream of its own. AirPlay, Sendspin and squeezelite do (they declare
  `PlayerFeature.MULTI_DEVICE_DSP`, see `helpers/audio.py` `is_grouping_preventing_dsp`). With
  Sonos, Cast groups, Snapcast, HEOS and Bluesound the leader passes one stream on, so a channel
  per speaker cannot be done there. Those brands pair speakers in their own app, which phase 1
  covers.
- A player holds one protocol per domain, and output selection, `play_media`, the state derivation
  and the grouping plan rely on that. A set that holds two Sendspin protocols would break it
  everywhere. A set that is one protocol of its provider does not: the core sees a delivered set.
- Only real Sendspin clients take part: ESPHome speakers, sendspin-cpp-cli, devices with Sendspin
  built in. Generic AirPlay and squeezelite devices wait for a user who asks. Each would need its
  own implementation in its provider, and their Sendspin bridge (`providers/sendspin/bridge_manager.py`)
  rides on their own protocol, which would stay a visible player of the same device. For them the
  old way stays: a sync group with left or right per speaker (`CONF_OUTPUT_CHANNELS`).

**Music Assistant holds the set; the speakers store it too.** Decided on 2026-11-19: the set is
held by Music Assistant and works with every Sendspin client. The Sendspin spec carries the same
information in Sendspin/spec#365 (multichannel groups): a player reports `multichannel_group` in
`client/state` with an `id` (32 random bytes in base64url), an optional `name` and, per speaker it
drives, a `channel`. A server sets it with the player command `set_multichannel_group`, offered in
`supported_commands`, and the player keeps it across reboots, the way `output_delay_ms` works. The
channel names are the 18 speaker positions of the FLAC channel mask (RFC 9639). The spec has no
`position` of a speaker in the room. Sendspin/spec#364 lets a server rename a client
(`set_name`); the provider does not use it on the speakers of a set. aiosendspin supports both from
12.1.0 (Sendspin/aiosendspin#660 and #661, in the server with music-assistant/server#8447). The
set's record uses the spec's values (the `id` format, the channel names).

**Model**
- The set is one Sendspin protocol: a stored, silent server-side client of type `MULTI_CHANNEL`,
  like the virtual players of the Sendspin provider (`providers/sendspin/provider.py`
  `create_virtual_player`), with `channel_layout` from the channels of its speakers. It gets no
  audio pipeline and does not count for the sample rate of the session
  (`providers/sendspin/multi_channel.py` `SendspinMultiChannelPlayer`).
- Its protocol id is `sendspin_mc_<group id>`. Its record holds per speaker the client id, name,
  channel and output delay as `speaker_<n>_*` values, written only by the player. The user sets
  the channel (swapping with the speaker that had it) and the output delay per speaker.
- Its speakers are not registered as protocols of their own while they belong to it. The provider
  knows the speakers of every stored set before the server starts, so the set and its speakers
  connect in any order. The set takes them into its session, where each gets a pipeline of its
  own (`providers/sendspin/playback.py` `SendspinPlaybackSession`).
- A channel is a `SpeakerChannel` of the models (`front_left`, `front_right`, `front_center`,
  `lfe`, ..., the names of the spec), next to `ChannelLayout`. The layouts the provider combines
  are `stereo`, `2.1` and `1.1` (see 2b), and `3.0`, `3.1`, `4.0`, `4.1`, `5.0`, `5.1` and `7.1`
  (`LAYOUT_CHANNELS`, see step 4 of the audio plan).

**Commands** (`controllers/players/multi_channel.py`), for a provider with
`ProviderFeature.CREATE_MULTI_CHANNEL_PLAYER`; Sendspin is the only one:
- `players/create_multi_channel_player(provider, name, members)`: `members` maps the player id of
  each speaker to its `SpeakerChannel`, or to a list of them; every speaker needs channels of its
  own.
- `players/add_multi_channel_speaker(player_id, speaker, channel)` and
  `players/remove_multi_channel_speaker(player_id, number)`, by the number in `speaker_<n>_*`.
  Both take an optional second speaker, for a pair that goes in or out in one step, and both are
  refused when the speakers would make up no layout. A removed speaker comes back as a player of its
  own; the speakers after it move up a number.
- `players/multi_channel_candidates(provider)`: the players whose speaker can go up in a set. A
  speaker already in a set, a bridge (which rides on another protocol of its device) and a web
  player cannot.
- `players/multi_channel_candidate_channel_counts(provider)`: how many channels the speaker of each
  candidate can play together.
- `players/multi_channel_layouts(provider)`: each layout with its channels in order.
- The provider implements `create_multi_channel_player`, `add_multi_channel_speakers`,
  `remove_multi_channel_speakers`, `get_multi_channel_candidates`,
  `get_multi_channel_candidate_channel_counts` and `get_multi_channel_layouts`
  (`models/player_provider.py`), on its own protocol ids.
- Combining or adding removes the speaker's own Sendspin protocol with `players.remove_protocol`:
  that protocol and its settings go, and its player when no other protocol of it is left. A
  speaker with another protocol (an ESPHome speaker that also comes in as a Home Assistant media
  player) keeps that player.

**Behaviour**
- A speaker that is away: while a main speaker of a stereo pair or 2.1 is away, the other main
  speaker plays every channel; in a set from 3.0 to 7.1 the others keep their own channels and the
  missing one is not heard. While the subwoofer is away, the main speakers play the full range. The
  set is unavailable while none of its main speakers is connected, and the playback it leads stops.
  The subwoofer is in the group only while a main speaker is. A speaker counts as away while it is
  disconnected or out of the group of its set; one that left by itself comes back at the next
  playback session or with its own switch (music-assistant/server#8447).
- Volume and mute: one level for the set, sent to every speaker; a level a speaker reports itself
  goes to the others.
- Taking a set apart is removing the set's player. The speakers register as Sendspin clients of
  their own again and come back as new players; one that is away does so once it connects.
- Stored on the speakers (music-assistant/server#8457): each speaker that offers
  `set_multichannel_group` gets the group id, the name of the set (at most 64 bytes) and its own
  channel whenever it differs from the set's record, at most once per connection, so two servers
  never keep overwriting each other. A speaker that cannot store a group plays in its set all the
  same.
- A speaker that leaves its set is let go of its group. The provider keeps those groups in its
  stored value `multi_channel_released_speakers` (per client id, at most 8). A group is first
  "to clear": the speaker gets it removed, also after being away or a restart. Once the speaker
  reports no group or another one, the group is "let go" and never touched on that speaker again,
  also when another server stores it there. Adding the speaker to that set by hand forgets it.
- Sets made elsewhere (music-assistant/server#8458): speakers that report a group the provider
  holds no set for become its multi-channel player, with the group id, the name (else the names
  of the speakers) and their channels. Only when every connected speaker that reports the group
  reports channels it can play (more than one only on a speaker that takes audio of that many
  channels), can go up in a set and was never let go of that group here, and their channels make up
  a layout. Otherwise the speakers stay as they are and nothing is stored on
  them; a speaker whose partner is not connected yet stays a player of its own until it is. A
  speaker that reports the group of a set the provider holds joins it on the same terms. A group
  that fails to combine leaves its speakers untouched and is not tried again before a restart.
- DSP: one DSP for the set, on its normal DSP page. In a stereo pair, 2.1 and 1.1 it runs on the
  stereo signal before each speaker takes its channel (`controllers/streams/audio.py`
  `get_player_output_plan`: the filters, then the pan to the channel), and a filter can
  already target front left or front right (`AudioChannel` of the models: PEQ bands, the preamp per
  channel, Balance). So each speaker can be
  corrected on its own. A set from 3.0 to 7.1 has every speaker as a target (step 6 of the audio
  plan). Per speaker there is only the channel and the output delay
  (`speaker_<n>_output_delay`, which also follows a delay the speaker reports itself).
- Grouping stays inside Sendspin. Other Sendspin players join the set's session. When the set joins
  another Sendspin leader, its speakers join that session with their channels. Group members and
  leaders leave the speakers out: a group lists the set. The set is a member of sync groups and
  universal groups like any Sendspin player (SCENARIOS GROUP-62, GROUP-63).
- The one addition outside the Sendspin provider: `get_player_output_plan` takes the channel of a
  speaker and whether a subwoofer plays along from the caller (`channels`, `with_subwoofer`), as a
  speaker of a set is no registered protocol. The Sendspin session calls it with the set's
  protocol id, so the set's DSP applies (`provider.speaker_output()` in
  `providers/sendspin/playback.py`).

**Interface** (music-assistant/frontend#3247, #3253, #3286, #3777, #3785)
- Every output row in a player's settings has a ⋮ menu: "Split off as its own player", and on a
  Sendspin output that can go up in a set "Make multi-channel player…".
- The dialog asks for the layout first, in one dropdown ("Stereo pair", "Stereo pair with
  subwoofer", "Speaker with subwoofer", and "3.0" to "7.1"), then a speaker for each channel (the
  first two with a swap button) and a name.
- The set's settings page lists its speakers (channel, name, online or not, output delay), with
  the subwoofer settings above them. Its menu has "Take apart", and "Add subwoofer…" or "Remove
  subwoofer", and the same for a centre, surround speakers and rear speakers where a layout is
  left. The header names the layout ("Multi-channel · Stereo pair").

**Stored data.** New only, so no migration step: the set's protocol record with its speakers, the
provider's `multi_channel_released_speakers`, and the group on the speakers. The Sendspin record of
a speaker goes when the user composes, which is the user's own action. Existing sync groups with
left and right are not converted.

**2a: stereo pair (#492).** The model above with two speakers, left and right
(music-assistant/server#7954). The speakers store the set and the provider recognizes sets made
elsewhere since music-assistant/server#8457 and #8458.

**2b: subwoofer (#493).** Built in music-assistant/server#7999 (a set with a subwoofer) and #8000
(adding a subwoofer to a stereo pair and removing it again). The layouts are `2.1`
(`front_left`, `front_right`, `lfe`) and `1.1` (`front_center` and `lfe`). The subwoofer and a
center speaker play the mono sum of both channels. A `2.1` set can also be one speaker on front
left and right with a subwoofer (#717, music-assistant/server#9262): a new set of one speaker
and a subwoofer is made that way when the speaker takes two-channel audio. It stays inside the
stereo pipeline: the
streams controller adds the crossover after the DSP of the set and the channel of the speaker
(`controllers/streams/audio.py` `_get_crossover_params`). Settings of the set, each stored only
once the user changes it; a change starts the stream again:
- crossover frequency, 40 to 200 Hz in steps of 10, default 80 (`crossover_frequency`);
- subwoofer level, -12 to 0 dB, default 0 (`subwoofer_level`);
- whether the subwoofer has a crossover of its own, default off (`subwoofer_own_crossover`): when
  off, the subwoofer is low-passed at the crossover frequency;
- whether the main speakers are high-passed, default on (`high_pass_main_speakers`).

Both filters are Linkwitz-Riley filters of 24 dB/octave; next to main speakers that play the full
range, the subwoofer gets one of 12 dB/octave. A player that splits the bass is never shown as bit
perfect.

**2c: multi-channel audio (#494, a story of its own).** Sources with more than two channels, an
upmix of stereo, and a pipeline and DSP that carry the channels. Described in
[multi-channel-audio.md](multi-channel-audio.md); its step 4 built the sets from 3.0 to 7.1 on
those of 2a and 2b.

**Kept open for 2c**
- The layout is an open list of speaker counts; a new one needs no change of the model.
- The channel of a speaker is a channel of the spec: a `SpeakerChannel`, named after the FLAC
  channel mask, which includes the channel names of Sendspin/spec#350. Never a filter string.
- A client that drives more than one speaker itself reports them as one group. The provider
  leaves such a group alone (`_find_reported_set`, `providers/sendspin/provider.py`), see step 5 of
  the audio plan.
- Every speaker keeps its own pipeline in the Sendspin session, so 2c changes what feeds a speaker
  and not how a set is built. The channel targets of the DSP grow with the layout.
- No new API or stored value says "two".

## Verification

- Scenarios with test ids in `controllers/players/SCENARIOS.md` (the ids in the header above).
  Tests on device data in the provider test folders; for Sendspin
  `tests/providers/sendspin/test_multi_channel*.py`.
- End-to-end lab with two virtual Sendspin speakers combined into a pair, alone and in a group
  (#492), and with a subwoofer (#493).
- Real devices: an Apple TV with HomePods (#486), a HomePod pair (#491), Sonos pairs and a Beam
  with surrounds (#487), a WiiM pair by the reporter of support discussion 6427 (#489), a Raumfeld
  room by the maintainer of that provider (music-assistant/server#7906). A Sendspin stereo pair of
  two speakers that do not store a group: create, volume, play, pause and resume, stop and take
  apart (music-assistant/server#8457). Storing a set on the speakers and finding a set made
  elsewhere ran against aiosendspin 12.1.0 clients in a local rig, also with two servers
  (music-assistant/server#8457, #8458). A Chromecast pair was not checked by a user.

## Still open

- Firmware: Sendspin/sendspin-cpp#309 (client names) is merged, #310 and #311 (multichannel groups,
  input names) are open, so no speaker firmware stores a set yet. Writing a set to the speakers and
  reading one back has only run against aiosendspin clients; the test on real speakers is the
  open item of #492.
- Brands without support for their sets (the table under
  [Raumfeld and other brands](#raumfeld-and-other-brands-490)) wait for a user with such a set.
- WiiM: the known limits listed in #489 wait for a user report.
- Home Assistant: on the released version the type reads `unknown`, and "Play on HomePods only"
  has no switch.
- Chromecast removes a child that is identified later with its own call, not with
  `remove_absorbed_players`.

Not planned: composing a pair out of separate AirPlay speakers, natively or through the Sendspin
bridge, which was asked for in a comment on #492. Composing stays a Sendspin feature
(decision 3), and those speakers keep a sync group with left or right per speaker. A stereo pair
of HomePods made in the Home app is a delivered set and already shows as one player (#491).
