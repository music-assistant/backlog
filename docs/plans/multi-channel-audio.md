# Multi-channel audio: surround sources on players that can play them

Status: decided with the maintainer on 2026-11-20, revised with him on 2026-12-11 and
2026-12-22, built from 2026-12-23 to 2026-12-30. Story: #494.
Owner: Marcel van der Veldt. This is the technical companion of the story on the project board,
written so it can be fed to an agent.

Built, on server `dev` and frontend `main`: the core (step 1, #563), the upmix of stereo music
(step 2, #564), Sendspin sessions and combined sets from 3.0 to 7.1 (step 4, #566), the Music
Assistant side of 5.1 and 7.1 on one Sendspin player (step 5, #567), DSP per speaker (step 6,
#568), a speaker that plays more than one channel (#717), surround on Sonos soundbars (#785), the
choice of the copy that fits the player (#790) and a mark for Dolby Atmos files.

What a user can play today:
- 5.1 on a Sonos soundbar that takes Dolby Digital Plus;
- 3.0 to 7.1 on a set of Sendspin speakers;
- 5.1 and 7.1 on a computer with the Python command line player of Sendspin.

Not built: the C++ Sendspin clients, which are in review (#712, #716). Other providers (step 3,
#565) are no part of the story. What is still open is listed under
[Still open](#still-open). The research on Atmos from Tidal (#569) is done, and Tidal's
Atmos editions play in 5.1 as a story of its own (#791).

This document describes what is built, checked on server `dev` at `a6eb66c80` and frontend `main`
at `8b29a6b5d` (2026-12-30), with models `1.1.283` and aiosendspin `14.0.2`. The client facts
under step 5 were checked on the same day, on the `main` branches of sendspin-cpp (`c54293b`),
sendspin-cpp-cli (`715f988`), sendspin-python-cli (`7a5b851`) and the community RAAT provider
(`marcelveldt/ma-provider-raat`, `a3087bf`). "Measured" means run with FFmpeg 9.0.2 on synthetic
audio with a different tone per channel. Paths are relative to `music_assistant/` in the server
unless they name another repository. The design as built, with its levels and accepted limits, is
documented in the server itself:
- `controllers/streams/README.md`, sections "Multi-channel Streams" and "Stream Source Selection";
- `providers/sendspin/README.md`, sections "Players with a 5.1 or 7.1 layout" and "Multi-channel
  players";
- `providers/sonos/README.md`, section "5.1 on a soundbar";
- `controllers/players/README.md`, the rules for a protocol whose device plays 5.1 or 7.1;
- `controllers/room_correction/README.md`, for what it refuses on such an output.

The page for provider authors is on the contributors site
(music-assistant/contributors.music-assistant.io#46). The user docs are merged into the beta docs
(music-assistant/music-assistant.io#1481, and #1507 for Sonos). Two additions are open and wait for
the next beta: which copy plays (#1529) and the other Sonos soundbars (#1511).

Words: multi-channel is the name of the feature and the word in code, the API and the UI, next
to a channel count, a `ChannelLayout` and a `SpeakerChannel`. Surround is shorthand, in this
plan and in the user docs, for audio with more than two channels (5.1 or 7.1). It is not a name
in code: a stereo pair is a multi-channel player too, so multi-channel alone does not say "more
than two channels". A set is a multi-channel player combined from Sendspin speakers.

## Problem

Before this story Music Assistant played every source as stereo.

- A source with more than two channels was mixed down at the first decode, and the same cap sat
  on the format of an item, of the flow stream, of live sources and of the output to a player.
- No player could say that it plays more than two channels. A protocol declared the codecs it
  plays, each with its sample rates, bit depths and ways of delivery, and no channel count.
- So a 5.1 album played as stereo on a surround sound card or an AV receiver. A community provider
  (music-assistant/community-catalog#46) works around it by reading a multi-channel local file
  from disk itself. That only works for local files and skips DSP, volume normalisation,
  crossfade and gapless playback.
- Users ask for it: music-assistant/support#5197 (16 votes) and music-assistant/support#4732
  (8 votes). An earlier attempt inside the old local audio provider, music-assistant/server#4919,
  was closed when that provider was retired (music-assistant/server#5965).

## Concept

A provider says how many channels its player takes, the user chooses 5.1 or 7.1 as the output
of that player, and the player gets its music in that layout. A set of Sendspin speakers has its
layout from the channels of its speakers.

- The channel counts are part of the playable formats of a player: each codec in that table lists
  the channel counts the player takes it in, two unless it says more. The same table already
  gives the codecs, sample rates and bit depths.
- A device says what it accepts, not which speakers hang on it: an HDMI output often takes eight
  channels with a 5.1 set behind it. So the user chooses. The setting "Output channel mode"
  (stereo, left, right or mono) also offers 5.1 and 7.1 on a player whose table lists six
  or eight channels. Stereo stays the default: a player that lists nothing, or that is not set
  to 5.1 or 7.1, gets exactly what it got before.
- One stream has one channel count and channel order from its start to its end: the order of
  FLAC and WAVE (front left, front right, centre, LFE, back left, back right, then side left and
  side right for 7.1). A stream the server hands to one player keeps that layout for every item,
  so gapless playback, crossfade and flow mode work as they do for stereo. Two kinds of player
  differ: a Sendspin session converts per player and pulls each item in its own width (step 4),
  and a Sonos soundbar gets surround items in a codec of their own (#785).
- A source with fewer channels is placed in that layout. A source with more is folded into it,
  at the level a surround source has on a stereo player.
- Inside the server audio travels in one of three widths: stereo, 5.1 or 7.1. `AudioFormat` has
  no field for it: six channels are always 5.1 and eight are always 7.1, which is also what FFmpeg
  assumes for raw audio (measured).
- Everything on the normal path keeps working for a surround stream: buffer, seek, pacing, volume
  normalisation, crossfade, and every DSP filter that does not depend on left and right.

## Decisions (2026-11-20, revised 2026-12-11, 2026-12-22, 2026-12-26 and 2026-12-30)

1. General support for every player that can take surround: the core is general and a provider
   lists what its players take. This story concentrates on the whole core and on Sendspin
   (revised 2026-12-22), with the Sonos soundbars next to it (decision 27). Now that the core is
   in, any other provider can list surround for its players by itself, community providers
   included. That lets the community provider of music-assistant/community-catalog#46 stop reading
   files itself.
2. Sources: everything that already reports its channel count. Own files, Plex, Jellyfin, Emby,
   OpenSubsonic, URLs and live sources. Streaming services stay stereo in this story: Tidal has an
   Atmos version of some tracks, and playing it in 5.1 is a story of its own (#791, see
   [the research](#research-atmos-from-tidal-569)).
3. Groups: each member gets what it can play, the surround player surround and the others the
   downmix. This works in a Sendspin group, where every member gets audio of its own. Any other
   group stays stereo.
4. DSP: what does not depend on left and right keeps working on a surround stream. Settings for
   front left and front right apply to the front pair. Balance, stereo width and crossfeed are
   skipped. Settings per centre, surround and subwoofer came with step 6.
5. A built-in upmixer for stereo sources: a select on a surround player, with the front speakers
   only as the default.
6. Order of building (revised 2026-12-22): the core first (step 1), then Sendspin. RAAT follows
   Sendspin (see decision 24 for what came of it). Other players that may take surround, such as
   MPD and DLNA (step 3), are no part of the story (decision 28). The steps keep their numbers.
7. The channel counts a player takes are part of its playable formats, not a property of their
   own. One table then says which codecs carry surround to a player, and it can later hold codecs
   a player decodes itself.
8. Surround is a choice in the existing setting "Output channel mode" (revised 2026-12-22,
   proposed in the community thread on Discord): 5.1 and 7.1 next to stereo, left, right and
   mono, on every player whose table lists six or eight channels, with stereo as the default.
   The choices exclude each other, so one list holds them and surround gets no setting of its
   own. No provider builds one either.
9. Combining speakers into one multi-channel player stays a Sendspin feature (2026-12-22): the
   sets that existed for stereo and 2.1 grew to 7.1 in step 4. Other players do not get it.
10. A speaker of a combined player plays one or more channels (2026-12-22): a Sendspin client
    can drive more than one speaker, so a stereo speaker is the front pair next to a subwoofer.
11. A stream keeps the width it started with, and a change of members does not restart it
    (2026-12-24). The restart on a change of layout sits in the Sendspin session, where members
    convert for themselves.
12. A speaker of a set that is away leaves its channel silent, and the others keep their own
    channel and play on without a restart (2026-12-24), as with a receiver. Mixing the missing
    channel into the others would turn them down and restart the music at every drop and return. A
    stereo pair and 2.1 keep their rule: the other main speaker plays every channel.
13. The subwoofer of a set plays the bass of every main speaker below the crossover plus the
    LFE channel of the music at +10 dB, with a limiter on the subwoofer only (2026-12-24). So a
    stereo source sounds as on a 2.1 set, and loud bass never turns the other speakers down.
14. The layouts of a set are stereo, 2.1, 1.1, 3.0, 3.1, 4.0, 4.1, 5.0, 5.1 and 7.1
    (2026-12-24). A centre and a subwoofer are added one at a time, surround and rear speakers as
    a pair: half a pair is no layout, and FFmpeg refuses to fold into one.
15. Stored DSP settings stay as they are, without a migration (2026-12-24). On a surround stream
    a high-pass or low-pass filter on "All" leaves the subwoofer channel alone, or a high-pass for
    small speakers would empty it. Every other filter on "All" runs on every channel. The stored
    stereo impulse response of a convolution is not used on 5.1 and 7.1.
16. Bass management for a single 5.1 or 7.1 player came together with the sets, on the same
    crossover, and not with DSP per speaker (2026-12-24).
17. Speaker distance is offered, and plays, on 5.1 and 7.1 only, combined sets from 3.0 to 7.1
    included (2026-12-24). A room correction measured at the seat already holds the arrival times
    of the front pair.
18. Room correction does not play on an output of more than two channels. It is refused with a
    reason instead of being measured and stored without effect (2026-12-24).
19. The setting of step 2 is called "Stereo upmix", with "Off (front speakers only)", "All channel
    stereo" and "Surround upmix" (2026-12-25). Its stored key and values did not change.
20. A queue can mix mono, stereo and multi-channel items, and the bass level of the subwoofer must
    not jump between them (2026-12-25). So every choice of "Stereo upmix" plays an item about as
    loud as "Off", with its bass on the front pair (see step 2).
21. A device that holds the subwoofer channel next to another channel is the set's real subwoofer
    (2026-12-25): the set has the crossover settings and the main speakers leave their bass to it.
22. The LFE channel of 5.1 and 7.1 music is not played on a 2.1 or 1.1 set (2026-12-25). It would
    cost the whole group the crossfade between such an item and a stereo item. It waits for a
    user of a 2.1 set who asks.
23. The universal group is no part of this story (2026-12-25). It always plays in stereo, and a
    multi-channel player in it gets the stereo mix.
24. Nothing is built for RAAT (2026-12-25): the one device that was tried announces one-channel
    and two-channel formats only.
25. A speaker of a set can play more than two channels (2026-12-25, built 2026-12-26). It is
    chosen when the set is made: the menu of an existing set does not offer one device on more
    positions than a pair, and that stays. Take the set apart and make it again.
26. The layout in the dialog that makes a set is one dropdown (2026-12-25), as the list grew to
    ten layouts.
27. Surround on Sonos soundbars is part of the story (2026-12-27, #785). A soundbar takes 5.1 in
    Dolby Digital Plus only, which is lossy, so only surround music goes out in it and stereo
    music stays lossless.
28. Step 3 (#565) is no part of the story (2026-12-28). MPD, DLNA and RAAT are not planned: they
    wait for a user who asks.
29. More than one subwoofer in a set is a feature of its own, after this story (2026-12-28). The
    spec allows it: several speakers may play the same channel. Today `LAYOUT_CHANNELS` names each
    channel once, and the players controller refuses a set with one channel on two speakers.
30. The copy of a track that plays follows the channels of the player (2026-12-29, #790). It is
    automatic, without a setting, and ranks after a source the user picked, "Prefer local" and the
    user's own accounts, and before quality.
31. The Atmos stream of a streaming service may be passed on undecoded (2026-12-29): by the
    server, paced at playback speed, and never as the address of the service (#625).
32. Dolby Atmos is a named field on the audio format and not a yes or no (2026-12-29). There is no
    migration: a file that is in the library already gets it when it changes or is read again.
33. The app shows the Dolby Atmos logo, unchanged and small, in the quality details and in the
    sources of a track, and not in track lists (2026-12-29).

## What depends on what

- Everything that is open builds on the core and on Sendspin, which are both on `dev`. No open
  item waits for another part of Music Assistant.
- 5.1 or 7.1 on a device that runs the C++ player needs the change in that player
  (Sendspin/sendspin-cpp-cli#147, #712). The Local Audio app then needs a release of it (#716).
- Handing the Atmos stream of Tidal to a player with audio passthrough is not planned yet. It
  builds on the passthrough of local files (#625).
- Step 3, for whoever picks it up, needs a device per provider that takes more than two channels.

## What FFmpeg does (measured)

| Case | Result |
|---|---|
| Raw PCM with 6 or 8 channels and no named layout | read as 5.1 and 7.1 |
| A 5.1 source with side surrounds, or a 6.0 source, decoded with `-ac 6` | lands in 5.1: the side pair on the back pair at full level, a back centre split over the back pair |
| Stereo into 6 channels (`-ac 6`) | front left and right carry it, the rest is silent |
| Mono into 5.1 | the centre only; duplicated to stereo first it stays on the front pair |
| Quad into 5.1 | front and back pairs filled, centre and LFE silent |
| 5.1 into 7.1 | six channels in place by name: the surround pair lands on the rear pair, the side pair is silent |
| The same with the source read as `5.1(side)` | the surround pair on the side pair, the rear pair silent |
| 5.1 into a layout with half a pair, such as 5.1 without one surround | refused: "Output channel layout ... is not supported" |
| 5.1 into stereo, into an integer format | centre and surrounds mixed in 3 dB down, the LFE dropped, the whole scaled down to stay clip-safe: 4.65 dB below one source channel |
| 5.1 into stereo, into a float format | the same mix NOT scaled down: 7.65 dB louder, and it can clip |
| The same with `aresample=ochl=stereo:rematrix_maxval=1` | the scaled-down level in every format |
| 6-channel FLAC and WAV output | FLAC marks 5.1; FFmpeg's WAV muxer writes the extensible header, also on a pipe (the server writes its own WAV header) |
| `equalizer`, `bass`, `treble`, `acompressor`, `alimiter`, `loudnorm`, `atempo`, `acrossfade`, `amix` on 5.1 | stay 5.1 |
| `pan` with a gain per channel on 5.1 | stays 5.1 |
| `afir` (convolution) with a stereo impulse response on 5.1 | the four other channels are lost |
| Loudness of one test file | -14.0 LUFS measured as 5.1, -15.7 LUFS measured on its stereo downmix |

## Step 1: a player that takes surround gets it (#563)

Built in music-assistant/server#9308 (folding down), #9300 (the core) and #9334 (the demo player
and the rule for a player that plays alone), and music-assistant/frontend#3750 (the notes on the
DSP page). `controllers/streams/README.md`, section "Multi-channel Streams", has the full rules.

**Declaring.** `PlayableFormat` (`models/player_protocol.py`) has `channels`, the channel counts
the player takes a stream of that codec in, `(2,)` by default. Six is 5.1 and eight is 7.1; no
other count is read. Its sample rates and bit depths hold for every count it lists, so a layout
that a device takes in other rates gets an entry of its own. `channel_layout` keeps describing the
speakers (a Sonos home theater set reports 5.1 there and still takes a stereo stream), so the two
stay separate.

**The setting.** "Output channel mode" (`output_channels`) of a player whose table lists six or
eight channels also offers those layouts, stored as the `ChannelLayout` values `5.1` and `7.1`,
and shows as a normal setting instead of an advanced one. Stereo stays the default. The value is
stored per protocol under the key it always had, so there was no migration step. A stored layout
stays a choice while the client is away. A set of speakers has no such setting: its speakers make
its layout.

**One helper answers "which layout does this stream get now"**
(`StreamsAudio.stream_channel_count()`). It gives the layout of the setting when the playable
formats list it for the codec the stream goes out in, and stereo otherwise. So MP3 and AAC stay
stereo without a rule of their own. The formats, the buffer, live sources and the announcement
route all ask it, so they cannot disagree.

**Only a player that plays alone gets a wide stream** (music-assistant/server#9334). A group, a
player that leads others and a player that plays along get stereo. The plan had a fixed rule here,
stereo for every protocol that can sync until step 4; now it depends on whether the player plays
with others at that moment. A stream keeps the width it started with, and the next start takes the
width the player gets by then (decision 11). A protocol that pulls its audio and converts per
player picks the width of each pull itself (`PlayerProtocol.pull_channel_count()`,
music-assistant/server#9358). Sendspin is the one that does.

**Folding down keeps the level.** FFmpeg scales its downmix only when the output is an integer
format (measured), so every fold uses explicit clip-safe coefficients (`rematrix_maxval=1`). This
also repaired a level error of multi-channel DSD, which folds in float.

**5.1 and 7.1.** A 5.1 source on a 7.1 player plays its surround pair on the surround speakers,
the side pair, and leaves the rear pair silent; a 7.1 source on a 5.1 player folds its rear pair
into the surround pair (music-assistant/server#9383). By itself FFmpeg puts the surround pair of a
5.1 source on the rear pair (see the table above).

**The audio buffer** holds the source's channels in the nearest width (a quad file in a 5.1
buffer), but never more than the player of its queue gets. A buffer of a wider source that was made
for another width is not used again. A buffer of more than two channels has the byte bound of a
DSD buffer. Buffers of a stereo player did not change.

**A mixed queue** keeps one format: a stereo item is widened where it is read from the buffer, after
its volume normalisation. Crossfade, smart fades and overlays mix in the format of the stream; an
overlay and an announcement land on the front pair.

**The output.** FLAC, WAV and raw PCM carry the layout. The server writes the header of a WAV
stream itself: more than two channels get the extensible header with the mask of the layout,
one or two keep the plain 44-byte header, as a Sonos rejects the extensible one.

**DSP.** What the core took on: the preamp per channel leaves the other channels alone, and balance,
stereo width, crossfeed and a stereo convolution are skipped on a surround stream, which the DSP
page says. Settings per speaker came with step 6. A surround stream has no live DSP stage
(`get_live_dsp_stream()` takes two channels only): a DSP change restarts playback, and the Loudness
filter keeps the bass it started with until the next stream start.

**Loudness and analysis.** Every analysis provider gets the stereo mix, at playback and in the
background scan. A stream that plays an item in 5.1 or 7.1 is turned down by the level that mix
loses (7.66 dB for 5.1, 9.89 dB for 7.1), so surround music plays as loud as stereo music
(music-assistant/server#9507, and #9529 for Sendspin). A loudness from tags or from a media server
counts as that of the surround audio itself. Values the background scan stored earlier stay as they
are (confirmed 2026-12-24).

**What it leaves alone.** The pacing on the stream endpoints, the filesystem-only background
analysis and the rule that decoded audio is never written to disk. No stored data changed: the
setting keeps its key and got two new values.

**For provider authors.** `_demo_player_provider` lists 5.1 and 7.1 on its first player, and the
contributors site has the text: list the channel counts in the playable formats, play the server's
stream, and expect one fixed channel order from the start of a stream to its end
(music-assistant/contributors.music-assistant.io#46).

**What the community provider can do now.** List six or eight channels in its playable formats and
play the server's stream for every source, as it does for stereo. Its own file reading and its
layout setting can go; its channel map setting stays, as the wiring of the sound card. Its author
knows this.

**Verification.** A test file with a different tone per channel goes through the item route, the
flow route and the PCM route; each tone is found on its own channel, with a stereo player as the
negative control.

## Step 2: the upmixer (#564)

Built in music-assistant/server#9325, #9390 (the names) and #9395 (level and bass).

"Stereo upmix" is a select on a player that offers 5.1 or 7.1, and on a set from 3.0 to 7.1. Its
stored key is `stereo_sources`, with these values:

- **Off (front speakers only)** (`front_speakers`, default): what step 1 does.
- **All channel stereo** (`all_speakers`): the left channel on every left speaker and the right
  channel on every right speaker. Centre and LFE stay silent.
- **Surround upmix** (`upmix`): FFmpeg's `surround` filter, which moves what left and right share
  to the centre and what is out of phase to the surrounds.

Music in 5.1 or 7.1 is never changed by it. A Sonos soundbar does not have it: its stereo music
never plays in a 5.1 stream.

**The same level and the same bass with every choice** (decision 20). The plan had plain copies at
full level. Measured, those played a stereo item 3 dB (5.1) or 4.8 dB (7.1) louder than "Off", and
the bass of a set's subwoofer would have differed by up to 9.5 dB between the two playback methods.
So the item is split at 250 Hz:
- Below it, a mono or stereo item plays on the front pair at its own level, whatever the choice. The
  subwoofer of a set and of bass management take their bass from there.
- Above it, "All channel stereo" gives each of the N speakers of a side 1/√N of the level, so
  together they are as loud as the one front speaker. "Surround upmix" gets back 2 dB of the 1 to
  3 dB the filter loses, 3 dB on a layout without a centre or without surround speakers.

Measured on synthetic audio: "All channel stereo" is as loud as "Off", and the upmix in 5.1 and 7.1
lies within 1 dB of it. Below the split the bass is about the same with every choice; the higher the
crossover is set, the more is left of a difference.

Measured for `surround`:
- It looks ahead half its window of 4096 samples. The output is trimmed so it lines up with the
  input to the sample, a group stays in sync and a track keeps its end.
- It runs with `lfe=0`: by default it copies the bass into the LFE channel while the speakers keep
  it, and a receiver that does its own bass management then plays it twice.

**Where it runs.** Where a mono or stereo item is read from the buffer into the wide format, after
the volume normalisation of that item. Only there is the channel count of the item known. The
filters have a memory, so a read that starts inside an item, or on the end of the item before it in
a continuous stream, starts them on the audio that came before; without that a seek or a join
clicks. Three joins can still step and wait for a user report (accepted 2026-12-25): the start of
each track on a player that plays its tracks gapless by itself, a join behind a track whose limiter
works at its very end, and a resume within the last seconds of a track.

**Not in this step.** The upmixer of a receiver itself (Dolby Surround, DTS Neural:X) only works
on a two-channel signal, so it never engages on a fixed 5.1 stream. A fourth choice "send stereo
as stereo" would need a stream that changes format between tracks, which costs crossfade across
such a change. It is left out until someone asks.

## Step 3: other providers: RAAT, MPD and DLNA (#565)

Not built, and no part of the story (decision 28). This section is the starting point for whoever
picks it up.

What can feed an AV receiver or a surround sound card, checked in source code and manuals:

| Route | Verdict |
|---|---|
| The receiver's own network input | Stereo. Denon, Marantz and Yamaha document two channels for FLAC and WAV; Sonos documents mono or stereo files |
| squeezelite | Stereo from end to end (`BYTES_PER_FRAME 8` in `squeezelite.h`); a 5.1 FLAC plays its first two channels |
| AirPlay, also to an Apple TV | Stereo |
| Chromecast | Google documents surround only as AC-3 or E-AC-3 passthrough, which is lossy |
| Sonos | A soundbar takes 5.1 in Dolby Digital Plus, which is built; see the section on Sonos below |
| A small computer on an HDMI input, with MPD | Should work now that Music Assistant can send 6-channel WAV, once the provider lists it: MPD takes up to 8 channels and puts FLAC order into the order of the sound device. No sync with other rooms |
| The same, with a software DLNA renderer (Kodi, upmpdcli) | Expected to work, not verified |
| A RAAT endpoint (a Roon Ready device or Roon Bridge), through the community provider | The endpoint lists the formats it takes with their channel counts; the provider keeps the stereo ones. The one device that was tried, an AV receiver, lists one and two channels only |
| The same computer, with the Local Audio app (sendspin-cpp-cli) | Step 5 |
| The same, with Snapcast | Possible in the library, but every client of a stream gets the same format |

So this step lists six and eight channels in the playable formats of these providers. The
choices 5.1 and 7.1 of step 1 then show up on their players, with stereo as the default. RAAT
also waits for a device that lists more than two channels.

- **MPD** is offered WAV and MP3 (`providers/mpd/player.py`: FLAC does not work there
  for an endless stream), and its default playback quality is the compressed one. MP3
  stays stereo, so surround needs the uncompressed level; the description of the setting says
  so. To verify on a real MPD: that it reads the WAV header of step 1 from an endless HTTP
  stream, and the channel order on an HDMI output.
- **DLNA** uses the default table (WAV, FLAC and MP3), so WAV and FLAC list the wide counts. A
  receiver or television that plays stereo only is not affected while the setting stays on
  stereo.
- **RAAT** (`marcelveldt/ma-provider-raat`, in the community catalog): nothing is built
  (decision 24). The endpoint reports every format as sample rate, bit depth and channel count, and
  the one device that was tried reports no more than two channels. What a device with more needs in
  the provider: pass the channel counts on in its playable formats for playing alone, and offer a
  Sendspin format of six or eight channels on its bridge for playing in a group. By the
  code the server takes both, but no bridge has offered more than two channels yet. To get 5.1 to an
  AV receiver, a Sendspin client on one of its HDMI inputs is the realistic way (step 5).

Size: small per provider. Another provider follows when someone shows a device that plays it.

## Step 4: Sendspin sessions and combined sets from 3.0 to 7.1 (#566)

Built on the combined sets of the multi-channel players epic (#484). `providers/sendspin/README.md`
has the full rules, with every accepted limit.

| Part | Pull requests |
|---|---|
| Sessions and groups | music-assistant/server#9358, #9365, #9384 |
| Bass management for one player | music-assistant/server#9387 |
| Adding and removing two speakers, reading a reported set | music-assistant/server#9388, #9398 |
| The sound of a set, also in a continuous stream | music-assistant/server#9403, #9407 |
| The sets themselves | music-assistant/server#9410, music-assistant/frontend#3777, #3785 |
| A speaker on more than two channels | music-assistant/server#9422, music-assistant/frontend#3787 |

### Sessions and groups

- **The session stays stereo and carries a wide copy next to it.** The plan had the session take
  the width of its widest member. As built, an item with more than two channels is pulled in 5.1
  or 7.1 while a member has such a layout, and each chunk carries both that audio and its stereo
  mix. So a stereo member, the history and an announcement work as before, and a group without
  a 5.1 or 7.1 member is not touched.
- **Every member converts for itself.** A 5.1 or 7.1 player and a set get their layout, a stereo
  member the stereo mix. A stereo item is pulled in stereo and placed by the "Stereo upmix" setting
  of each member. Members through a bridge (AirPlay, Cast, squeezelite) are stereo members.
- **A stereo item and a 5.1 or 7.1 item play gapless, without a crossfade**, when the session pulls
  item by item: they are pulled in different widths, and a crossfade is mixed in one.
- **A continuous stream (flow mode)** is one stream, so it has a layout only when every member has
  the same one. A group with different layouts gets the stereo mix, which each member places by its
  own "Stereo upmix" setting.
- **A stream keeps the layout of each member until its next start.** When a member joins or its
  layout changes, the session looks a second later whether it has to start again, and does so once,
  at the position it has. Nothing restarts when the last 5.1 or 7.1 member leaves.
- **The universal group** always plays in stereo and is no part of this (decision 23).

### Sets from 3.0 to 7.1

- **The layouts** are one table (`LAYOUT_CHANNELS`, `providers/sendspin/multi_channel.py`), which
  the API serves to the dialog. The surround pair of a set is `side_left` and `side_right`, the
  rear pair of 7.1 `back_left` and `back_right`, so a 5.1 set grows to 7.1 without moving a channel.
  On the speakers of a set without rear speakers the surround pair is stored under the names of the
  rear pair, as the Sendspin spec names it for 5.1.
- **What a speaker plays.** A set with a centre, surround or rear speakers plays in a 5.1 stream, or
  a 7.1 stream with rear speakers. Each item is first brought into the layout of the set, then each
  speaker picks its own channels. A channel of the music without a speaker goes to the speakers next
  to it, as the centre to the front pair of a 4.0 set. The exception is the LFE channel, which is
  dropped on a set without a subwoofer. A stereo pair, 2.1 and 1.1 stay in the stereo stream.
- **A speaker that is away** leaves its channel silent (decision 12). The music plays on without a
  gap and the state line of the speaker says so. While the subwoofer is away the main speakers play
  the full range; its leaving and its return do restart the stream. In a stereo pair and 2.1 the
  other main speaker plays every channel until it is back.
- **The subwoofer** (decision 13) gets half of the low-passed bass of each main speaker plus the
  LFE of the music at 1.58, which is 10 dB above that, then its level, the DSP of the set and a
  limiter at full scale on the subwoofer alone. Of a stereo item it plays the bass of the front
  pair, as on a 2.1 set. The crossover settings are those of 2.1. With "The subwoofer has its
  own crossover" on, the bass of a 5.1 or 7.1 item is low-passed at 200 Hz, as the full range of
  five or seven speakers would keep the limiter busy.
- **The LFE next to another channel on one device**, such as a stereo amplifier on centre and
  subwoofer, plays on each output what a device of its own would play (decision 21).
- **On a 2.1 or 1.1 set** 5.1 and 7.1 music plays as its stereo mix, without the LFE channel
  (decision 22).
- **Growing and shrinking.** The commands that add and remove a speaker take an optional second one,
  so a surround or rear pair goes in or out in one step, or not at all. The menu of the set offers
  what leaves a layout.
- **Sets made elsewhere.** The speakers that report one group are read as a whole, so a set of any
  layout in the table is recognised, and speakers that connect later join when the set with them
  makes up a layout again.
- **Several sets in one group** follow the rules above: item by item each plays its own layout, and
  a continuous stream needs the same layout for all.

### Bass management for one 5.1 or 7.1 player

A setting of a player that offers 5.1 or 7.1, off by default, for an amplifier that does not do
this itself. The bass of the main speakers below the crossover frequency (40 to 200 Hz, default 80)
plays on the LFE channel, each speaker 10 dB lower, because the amplifier or receiver plays that
channel 10 dB louder. The main speakers are high-passed, and a limiter works on the LFE channel
only. It is the same sum as that of the subwoofer of a set. It was planned as part of step 6
(decision 16).

### A speaker that plays more than one channel

Decided with the maintainer on 2026-12-22 (decision 10), after the community thread asked for a
stereo amplifier as the front pair next to a subwoofer and surround speakers, and for three
stereo players that together play 5.1.

The design:
- A speaker of a set holds a list of channels, in the order of the channels in its stream
  (`SetSpeaker`). The layout of the set is every channel of all its speakers together, each
  channel once, looked up in `LAYOUT_CHANNELS`. A set has at least two speakers, so one device that
  plays all of 5.1 or 7.1 uses "Output channel mode" instead.
- A speaker plays more than one channel only when its client takes audio of exactly that many: one
  of its formats has that many channels. This is the rule of the spec, and aiosendspin raises when a
  group that breaks it is stored on a client (see step 5).
- In a stereo pair, 2.1 and 1.1 a speaker holds one channel, or front left and right. In a wider
  set it holds any of the channels of the set.
- The API takes one channel or a list of channels per speaker. One channel keeps working. The API
  schema version stayed as it was: only the bundled frontend calls these commands.
- The group stored on a speaker lists every channel it plays, in stream order, and a set that
  speakers report with more than one channel each is recognised.
- The channel setting of a speaker shows its channels as one choice, such as "Left + right".

One or two channels (#717), built in music-assistant/server#9262 and music-assistant/frontend#3734:
- A speaker that holds front left and front right gets the stereo signal as it is, through the
  crossover settings of the set when it has a subwoofer. `2.1` can then be two devices: a stereo
  speaker and a subwoofer.
- A new set of one speaker and a subwoofer plays the speaker in stereo when its client takes
  two-channel audio, and the mono sum when it takes one channel only.
- A speaker on front left and right is always streamed in a two-channel format, also when its
  client lists or asks for a one-channel format first. When the codec it is streamed in has no
  two-channel format, it gets the codec of its first two-channel format.
- Sets that exist stay as they are stored (decided 2026-12-22): the main speaker of a `1.1` set
  keeps playing mono until the user picks "Left + right" in its channel setting.
- Stored data (decided 2026-12-22): `speaker_<n>_channel` keeps its name and holds a list. A
  single value, as 2.11 stored it, reads as a list of one. There is no migration step.

More than two channels (decision 25), built in music-assistant/server#9422 and
music-assistant/frontend#3787, such as a device that takes six channels of a 7.1 set next to two
rear speakers:
- The server lists per candidate speaker how many channels it can play together
  (`players/multi_channel_candidate_channel_counts`).
- In the dialog the user picks the same device for each of its channels. When a device can not play
  the number that is picked, the dialog says which numbers it can play, and "Create" stays off.
- No known device takes more than two channels in a set yet. It is tested with simulated clients.

## Step 5: surround on one Sendspin player (sound card or HDMI, #567)

For a computer with a surround sound card, or on an HDMI input of a receiver, in sync with the
rest of the house. The side of Music Assistant is built, and the Python command line player offers
the formats. What is missing is the C++ player, which the Local Audio app ships.

**Music Assistant** (music-assistant/server#9365). A client that lists formats with six or eight
channels gets the choices 5.1 and 7.1 in "Output channel mode". With one chosen it is streamed in
that layout, in a codec of the playback quality the user stored, or in any codec when none is
stored or the client offers none of that quality. When its formats of that quality lack the
layout, the player gets stereo. The server always sets the format of such a client, so a format
the client asks for itself never takes the layout away. The stream has FLAC order.

One part of the plan is not built: reading which speakers a client drives. A single client that
reports a multichannel group with more than one speaker on itself is left alone, without a log
line, and stays a player of its own (`_find_reported_set`, `providers/sendspin/provider.py`). It
can still be set to 5.1 or 7.1 by hand. Whether the report should choose the layout is open
until a client sends one.

**The spec:**
- A player may offer one to eight channels per format, one or two for Opus (Sendspin/spec#350,
  merged 2026-12-02). The channel order is fixed for the source role only, as FLAC order. The
  stream of a player has no fixed order on purpose: a player says which speakers it drives
  through its multichannel group, one to eight of them "in the order of the channels in its
  stream" (Sendspin/spec#365, merged 2026-12-02).
- A server only sends a format the player listed, matched on codec, channels and sample rate, and
  on bit depth for PCM and FLAC; a player closes the connection on any other (Sendspin/spec#385).
- A `'switch'` from one member of a multichannel group moves the group's available members
  together, as one client (Sendspin/spec#383).

**aiosendspin** encodes one to eight channels in PCM and FLAC, per client. Opus is mono or stereo.
Storing a multichannel group of more than one speaker on a player raises a `ValueError` unless one
of the player's formats has exactly as many channels as the group has speakers; Music Assistant
stores no group on such a speaker. Its Python client takes one to eight channels since 14.0.1
(Sendspin/aiosendspin#715, in the server with music-assistant/server#9372). In a test a
six-channel client and two stereo clients play one 7.1 set through the server, and each channel
arrives in its place (music-assistant/server#9422, #713).

**The clients:**
- **The Python command line player** (`Sendspin/sendspin-python-cli`, #713) offers 5.1 and 7.1
  behind its stereo formats when its sound device takes six or eight channels
  (`detect_supported_audio_formats`, `sendspin/audio_devices.py`). It writes the channels in the
  order of the device: that of ALSA on Linux, and the one the device reports on macOS. Not
  supported are the HDMI outputs of boards such as a Raspberry Pi, which use another order. Built in
  Sendspin/sendspin-python-cli#376. #377 keeps the music playing when the server replaces audio it
  sent ahead, and #378 is the channel order on macOS. It is out as `sendspin` 10.0.0.
- **sendspin-cpp** takes up to eight channels and hands the audio on in stream order. Storing a
  multichannel group on the player is in review (Sendspin/sendspin-cpp#310); a speaker of a set with
  more than one output needs it to say which output plays which channel (#712).
- **The C++ command line player** (`Sendspin/sendspin-cpp-cli`) offers one channel count: two
  whenever the device takes two (`advertised_channels`, `src/supported_formats.cpp`). Two drafts are
  in review (#712). Sendspin/sendspin-cpp-cli#147 offers 5.1 and 7.1 on ALSA, PulseAudio and
  PipeWire when the output has the channels, and puts each one in its place: ALSA orders 5.1
  differently from FLAC. #148 adds `--channel-map`, to name the speaker on each output by hand.
  Both are measured on virtual outputs only.
- **The Local Audio app** (`music-assistant/local-audio-addon`, #716) ships that player and plays
  through the audio server of Home Assistant, where a sound card sits on its stereo profile. The
  draft music-assistant/local-audio-addon#75 adds the option `output_card_profile`, which puts the
  card on a 5.1 or 7.1 profile. It needs a release of the player with Sendspin/sendspin-cpp-cli#147.

**Without such a client**, a device that presents one Sendspin client per output of its sound card,
with those clients combined into a set of step 4, plays 5.1 or 7.1 too.

## Step 6: DSP per speaker (#568)

Built in music-assistant/models#539, music-assistant/server#9363 and #9376, and
music-assistant/frontend#3744, #3769 and #3783.

- **Every speaker is a target** (`AudioChannel` of the models): front left and right, centre, LFE,
  surround left and right (`SL`, `SR`) and rear left and right (`BL`, `BR`, 7.1 only). A setting
  names the speaker and not the channel of a layout, so a surround setting stays when the output
  changes between 5.1 and 7.1. A filter for a speaker the stream does not have is left out.
- **Per speaker:** bands of the equaliser, high-pass and low-pass, the preamp, an impulse response
  and the distance. Every other filter that does not depend on left and right runs on all channels.
- **"All" and the subwoofer channel** (decision 15): a high-pass or low-pass on "All" leaves the
  LFE alone, as a filter and as a band of the equaliser. One set on the LFE itself runs on it.
- **Speaker distance** is a filter of its own: the nearer speakers are delayed to match the
  farthest one. It is offered on 5.1, 7.1 and the sets from 3.0 to 7.1, and delays nothing on a
  stereo stream (decision 17).
- **Convolution** uses an impulse response per speaker. The stored stereo one is not used on 5.1 and
  7.1; a single player uses it again once its output is back on stereo.
- **On a set** there is one DSP for all its speakers, and a filter for a speaker works on what that
  speaker plays, the bass a subwoofer gets included.
- **Stored settings** stayed as they were, without a migration. A client on models before 1.1.274
  reads the new channel names as "all channels", so it shows a centre-only setting as one for every
  channel.

**Room correction** does not play on an output of more than two channels (decision 18). The server
refuses to measure, preview and compare there with the code `multi_channel_output`, and the setting
carries it as `unavailable_reason` (music-assistant/models#542, music-assistant/server#9380). The
frontend shows the reason (music-assistant/frontend#3770), with a text of its own for a set, which
can not be put back on stereo (music-assistant/frontend#3789). A stored correction is kept and plays
again once the output is stereo.

## The copy that fits the player (#790)

Built in music-assistant/server#9557 and #9558. `controllers/streams/README.md`, section "Stream
Source Selection", has the full rules.

A library track can have a stereo and a surround copy, such as two files of one album. A player that
plays more than two channels gets the surround copy, and any other player the stereo copy, also when
the surround one has the better quality. This is automatic and has no setting.

- **The order** (`rank_stream_sources()`, `controllers/streams/stream_sources.py`): the copy the
  item is pinned to, a local source with "Prefer local", the user's own accounts, a copy whose
  channels fit, then quality. So a lossy 5.1 copy plays before a lossless stereo one on a 5.1
  player. A copy whose channel count its provider does not report counts as stereo.
- **What the player plays** is the most channels a track can get on it
  (`StreamsAudio.queue_channel_count()`), so the setting "Output channel mode" and the layout of a
  set decide. A group that plays in stereo gets the stereo copy.
- **A sync group that is not playing** is judged by what it plays once it has formed: the width of
  the member that would lead, with the others in its group (`SyncGroupPlayer.pull_channel_count()`).
  So its first track is chosen like the ones after it.
- **An album** plays from one source, chosen when it is queued. The sources rank in a similar
  way: a local one with "Prefer local", the user's own accounts, a source that lists every track,
  the largest share of copies that fit, then quality. When that source has a track more than once,
  such as a stereo and a 5.1 folder, the copy that ranks first plays (`_best_served_copy()`,
  `controllers/player_queues/media_resolver.py`).
- **The upgrade to a better source** never replaces a copy that fits by one that does not.

Accepted limits:
- An album that plays "Only tracks in your library" takes the copy with the lowest id of the source.
- Two editions of an album on one streaming service are compared only for a track that is in the
  library with both.
- An item that can not go out in the surround codec of a Sonos soundbar, such as one on repeat with
  a crossfade, plays the stereo mix of its 5.1 copy.

## Surround on Sonos soundbars (#785)

Built in music-assistant/server#9497 (the core), #9498 (the Beam (Gen 2)) and #9538 (the Arc, Arc
SL, Arc Ultra and Beam Ultra). `providers/sonos/README.md`, section "5.1 on a soundbar", has the
details.

- **One codec.** A soundbar plays 5.1 as Dolby Digital Plus (`eac3`) over HLS. Of 5.1 FLAC over HLS
  it plays front left and right only, ALAC stays silent, and 5.1 FLAC and WAV files are refused. So
  its playable formats list six channels for that codec and for no other.
- **A layout in another codec** (`ItemDelivery.multi_channel_codec()`). With "Output channel mode"
  on 5.1, an item with more than two channels goes out in that codec, at 1024 kbit/s and so not
  lossless. Everything else keeps the codec of the playback quality: stereo music stays FLAC, and
  the soundbar spreads it over its speakers itself. Volume normalisation and DSP work on both.
- **Stereo** is what a group, a continuous stream, a radio station, a live source and an
  announcement get.
- **The setting** has a help text of its own for such a player (music-assistant/server#9565), next
  to the one for a stereo player and the one for a player with "Stereo upmix".
- **Two surround items** do not follow each other fully gapless: the codec has a fixed frame length,
  which leaves up to 32 ms between them.

On a Beam (Gen 2) with two surround speakers each channel plays from its own speaker. The Arc,
Arc SL, Arc Ultra and Beam Ultra are not tested: they are the models Sonos names Dolby Digital Plus
for, and a user played that format on an Arc Ultra (music-assistant/server#8306).

These soundbars also decode Atmos. Passing a local Atmos file on undecoded is a story of its own
(#625), and it is built (music-assistant/server#9544, #9545, #9549 and #9582). The author of the
earlier draft music-assistant/server#8306 calls that draft superseded.

## Dolby Atmos files are recognised and shown

Built in music-assistant/models#558, music-assistant/server#9595 and
music-assistant/frontend#3876. It marks the format and changes nothing about how a file plays:
decoded, an Atmos file in Dolby Digital Plus plays as its 5.1 mix. Playing Atmos as Atmos is #625.

- **The field** is `AudioFormat.spatial_format`, a `SpatialFormat` (`dolby_atmos`) or empty. It plays
  no part in the comparison of two formats. `API_SCHEMA_VERSION` is 148 with it.
- **Local files** get it from the profile FFmpeg reports (`spatial_format_from_profile()`,
  `helpers/ffmpeg.py`), for Dolby Digital Plus and Dolby TrueHD. A stream that is passed through
  has it on its output too. There is no migration (decision 32).
- **The app** shows the Dolby Atmos logo in the quality details and in the sources of a track, and
  only its symbol where there is little room.

Checked with a real Atmos file in Dolby Digital Plus on a test server, not on a real soundbar. Dolby
TrueHD is covered by a unit test only.

## Research: Atmos from Tidal (#569)

Done. The outcome: Tidal's Atmos editions play in 5.1 as a story of its own (#791), with a
**Dolby Atmos** switch in the Tidal settings that is off by default.

- Tidal delivers Atmos as Dolby Digital Plus with object data (`EAC3_JOC`): a lossy 5.1 mix plus
  data from which an Atmos decoder rebuilds the objects. FFmpeg decodes the 5.1 mix only, so
  decoding it ourselves gives lossy 5.1 (768 kbps) without height channels.
- Checked on 2026-12-29 with Music Assistant's own client: one track answers stereo (FLAC) or Atmos
  (E-AC-3) by one parameter of the playback request, the Atmos stream comes without protection, and
  FFmpeg decodes its 5.1 mix without errors.
- An Atmos edition is an album or track with an id of its own at Tidal. With the switch on, the
  provider lists it as a version of its own and asks for its Atmos stream
  (`_fetch_playback_info` in `providers/tidal/streaming.py`); the server plays the 5.1 mix and
  mixes it down for a stereo player. With the switch off it asks for stereo, and Tidal then answers
  with the stereo version of the edition.
- Tidal has no gain value for the Atmos mix, so its volume is levelled with the server's own
  measurement. An album that is not measured yet is never turned up beyond the level it is
  mastered at.
- Handing the stream over undecoded to a device that decodes Atmos is allowed through the server
  only, paced at playback speed and never as Tidal's own address (decision 31). The passthrough that
  is built (#625) takes local files only; Tidal's stream is a later step that is not planned yet.
- What Tidal gives a client is never found out by trying other clients or device identities.

## Kept open

- Three widths (stereo, 5.1, 7.1) cover every layout of `ChannelLayout`. Height channels
  are not among them: 5.1.2 has eight channels as 7.1 has, and wider layouts have more. They would
  need a layout on `AudioFormat`, which nothing here rules out.
- A layout in a setting or in the API is a `ChannelLayout` and a channel is a `SpeakerChannel`,
  never a filter string. Only the playable formats count channels, as `AudioFormat` does.
- The layout a player gets its stream in is separate from the layout of its speakers.
- A stream that follows the channel count of the source (step 2, "not in this step") stays
  possible: it is a choice per player on top of the fixed layout.
- The playable formats also say which codecs a player decodes itself
  (`PlayableFormat.passthrough`), to be handed over without decoding. That passthrough is a story of
  its own (#625), built for local Atmos files. The Atmos stream of a service can follow.

## Verification

- Steps 1, 2 and 6: unit and route tests in the server with a tone per channel, on the format
  choices, the fold, the upmix and the DSP filters at 5.1 and 7.1, with a stereo player as the
  negative control.
- Step 4: tests with a real push stream and FFmpeg, and one with real Python clients
  (music-assistant/server#9422). On real devices, a Home Assistant Connect AUX-2 and a Home
  Assistant Voice PE played as a 4.0 and as a 3.1 set, with their line outputs recorded: each played
  where it should with "Off", "All channel stereo" and "Surround upmix", and both were players of
  their own again after the set was taken apart (music-assistant/server#9410).
- The lab plays a 5.1 set of three virtual Sendspin players, with a tone per channel that is found at
  its own speaker and nowhere else (music-assistant/end-to-end-test-lab#92), and checks that a set
  plays surround music as loud as a stereo speaker does (#95). It also runs the Python command line
  player on a virtual 5.1 sound card, set to 5.1 in Music Assistant (#96).
- Step 5 on real speakers: a 5.1 speaker test from a MacBook over HDMI into an AV receiver plays
  every channel on its own speaker (Sendspin/sendspin-python-cli#378).
- Sonos: a listening test per channel on a Beam (Gen 2) with two surround speakers (#785).
- The choice of the copy: unit tests, and the Sendspin checks on two real speakers
  (music-assistant/server#9557). Not played on a real surround speaker.
- Not checked on real devices: 5.1 and 7.1 music on a set, the bass on the subwoofer channel of a
  set, a set with a client that takes more than two channels, 7.1 on any player, and a single
  Sendspin player over HDMI on Linux or over USB.
- Still to verify once it is built: step 5 with the C++ player and the Local Audio app on a device
  with a 6-channel output.

## Still open

The open parts of #494 are #567, #570, #712 and #716.

- **The C++ clients.** The command line player offers 5.1 and 7.1 with a channel map, and
  sendspin-cpp stores a multichannel group (#712). The Local Audio app ships that player and puts the
  sound card on its surround profile (#716). All of it is in review; see step 5.
- **The user docs** (#570): music-assistant/music-assistant.io#1529, on which copy plays, goes live
  with the next beta.
- **A client that reports more than one speaker of its own** is left alone (step 5).

Waiting for a user who asks: other providers (step 3, #565), the LFE channel on a 2.1 or 1.1 set
(decision 22), sending stereo as stereo to a receiver with an upmixer of its own (step 2), 7.0 as a
layout of a set, and the best of two editions of an album on one streaming service (#790). More than
one subwoofer in a set is a feature of its own after this story (decision 29).
