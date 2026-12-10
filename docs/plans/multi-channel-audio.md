# Multi-channel audio: surround sources on players that can play them

Status: decided with the maintainer on 2026-11-20, revised with him on 2026-12-11. Story: #494.
Owner: Marcel van der Veldt. This is the technical companion of the story on the project board,
written so it can be fed to an agent for implementation.

Claims marked "verified" were checked on server `dev` at `2b14783db` (2026-12-11), models
`1.1.262`, aiosendspin `13.1.0`, the Sendspin spec `main` at `daf681a`, sendspin-cpp `main` at
`58c3662`, sendspin-cpp-cli at `715f988` and the community RAAT provider
(`marcelveldt/ma-provider-raat`) at `0ddcc2f`. "Measured" means run with FFmpeg 9.0.2 on synthetic
audio with a different tone per channel. Paths are relative to `music_assistant/` in the server
unless they name another repository. The server moves fast: when a line number no longer fits,
find the code by the name given with it. A second reviewer checked the design of steps 1 to 4
against the code on 2026-11-20; what it found is worked in.

## Problem

Music Assistant plays every source as stereo.

- A source with more than two channels is mixed down at the first decode:
  `helpers/audio.py:761,767` (`decoded_pcm_format`, `channels=min(arriving.channels, 2)`), which
  sets the format of the audio buffer. The same cap sits on the format of one item
  (`select_pcm_format`, `controllers/streams/audio.py:1546`, and `:1548` for crossfade and
  overlays), of the flow stream (`:1624`), of live sources (`:5584`) and of the output to a player
  (`_output_format`, `:5455`: one or two channels). Verified.
- No player can say that it plays more than two channels. A protocol declares the codecs it
  plays, each with its sample rates, bit depths and ways of delivery (`PlayableFormat`,
  `models/player_protocol.py:159`; `playable_formats`, `:450`), and no channel count. Verified.
- So a 5.1 album plays as stereo on a surround sound card or an AV receiver. A community provider
  (music-assistant/community-catalog#46) works around it by reading a multi-channel local file
  from disk itself. That only works for local files and skips DSP, volume normalisation,
  crossfade and gapless playback.
- Users ask for it: music-assistant/support#5197 (16 votes) and music-assistant/support#4732
  (8 votes). An earlier attempt inside the old local audio provider, music-assistant/server#4919,
  was closed when that provider was retired (music-assistant/server#5965).

## Concept

A provider says how many channels its player takes, the user turns surround output on, and the
player gets every stream in that layout.

- The channel counts are part of the playable formats of a player: each codec in that table lists
  the channel counts the player takes it in, two unless it says more. The same table already
  gives the codecs, sample rates and bit depths.
- A device says what it accepts, not which speakers hang on it: an HDMI output often takes eight
  channels with a 5.1 set behind it. So a player whose table lists six or eight channels gets a
  setting "Surround output" (off, 5.1 or 7.1), off by default. A player that lists nothing, or
  whose setting is off, gets exactly what it gets today.
- A stream to a surround player always has the same channel count and channel order: the order of
  FLAC and WAVE (front left, front right, centre, LFE, back left, back right, then side left and
  side right for 7.1). It does not change between tracks, so gapless playback, crossfade and flow
  mode work as they do for stereo.
- A source with fewer channels is placed in that layout. A source with more is folded into it,
  at the level a surround source has on a stereo player today.
- Inside the server audio travels in one of three widths: stereo, 5.1 or 7.1. `AudioFormat` gets
  no new field: six channels are always 5.1 and eight are always 7.1, which is also what FFmpeg
  assumes for raw audio (measured).
- Everything on the normal path keeps working for a surround stream: buffer, seek, pacing, volume
  normalisation, crossfade, and every DSP filter that does not depend on left and right.

## Decisions (2026-11-20, revised 2026-12-11)

1. General support for every player that can take surround, starting with a sound card or HDMI
   output through a provider. That lets the community provider stop reading files itself.
2. Sources: everything that already reports its channel count. Own files (`helpers/tags.py:803`),
   Plex (`providers/plex/__init__.py:1135`), Jellyfin (`providers/jellyfin/parsers.py:206`), Emby
   (`providers/emby/parsers.py:462`), OpenSubsonic (`providers/opensubsonic/parsers.py:161`),
   URLs and live sources. Streaming services stay stereo: Tidal asks for the stereo version on
   purpose (`providers/tidal/streaming.py:165`). Whether the Atmos version of a Tidal track may
   be used at all is research for later, not a build step.
3. Groups: each member gets what it can play, the surround player surround and the others the
   downmix. In step 1 a group stays stereo; surround in a group comes with the Sendspin step.
4. DSP: what does not depend on left and right keeps working on a surround stream. Settings for
   front left and front right apply to the front pair. Balance, stereo width and crossfeed are
   skipped. DSP per centre, surround and subwoofer is a later step.
5. A built-in upmixer for stereo sources: a select on a surround player, with "front speakers
   only" as the default.
6. Order: the core and a provider that lists surround (step 1), the upmixer (2), the first
   providers: MPD, DLNA and RAAT (3), Sendspin sessions and combined surround sets (4), a
   Sendspin player that plays surround itself (5), DSP per channel (6).
7. The channel counts a player takes are part of its playable formats, not a property of their
   own. One table then says which codecs carry surround to a player, and it can later hold codecs
   a player decodes itself.
8. One general setting "Surround output" (off, 5.1, 7.1), off by default, on every player whose
   table lists six or eight channels. No provider builds a setting of its own for it.

## What FFmpeg does (measured)

| Case | Result |
|---|---|
| Raw PCM with 6 or 8 channels and no named layout | read as 5.1 and 7.1 |
| A 5.1 source with side surrounds, or a 6.0 source, decoded with `-ac 6` | lands in 5.1: the side pair on the back pair at full level, a back centre split over the back pair |
| Stereo into 6 channels (`-ac 6`) | front left and right carry it, the rest is silent |
| Mono into 5.1 | the centre only; duplicated to stereo first it stays on the front pair |
| Quad into 5.1 | front and back pairs filled, centre and LFE silent |
| 5.1 into 7.1 | six channels in place, the side pair silent |
| 5.1 into stereo, into an integer format (today's downmix) | centre and surrounds mixed in 3 dB down, the LFE dropped, the whole scaled down to stay clip-safe: 4.65 dB below one source channel |
| 5.1 into stereo, into a float format | the same mix NOT scaled down: 7.65 dB louder, and it can clip |
| The same with `aresample=ochl=stereo:rematrix_maxval=1` | the scaled-down level in every format |
| 6-channel FLAC and WAV output | FLAC marks 5.1; FFmpeg's WAV muxer writes the extensible header, also on a pipe (the server writes its own WAV header, see step 1) |
| `equalizer`, `bass`, `treble`, `acompressor`, `alimiter`, `loudnorm`, `atempo`, `acrossfade`, `amix` on 5.1 | stay 5.1 |
| `pan` with a gain per channel on 5.1 | stays 5.1 |
| `afir` (convolution) with a stereo impulse response on 5.1 | the four other channels are lost |
| Loudness of one test file | -14.0 LUFS measured as 5.1, -15.7 LUFS measured on its stereo downmix |

## Step 1: a player that takes surround gets it

**Declaring.** `PlayableFormat` (`models/player_protocol.py:159`) gets the channel counts the
player takes a stream of that codec in, `(2,)` by default. Six is 5.1 and eight is 7.1; step 1
reads no other count. The table lives in the server, so there is no models release, and the
field has a default, so the 17 providers that give a table of their own keep working unchanged.
`channel_layout` (`:210,318`) keeps describing the speakers (a Sonos home theater set reports
5.1 there and still takes a stereo stream), so the two stay separate.

**The setting.** A player whose table lists six or eight channels gets "Surround output" with
the layouts the table gives (off, 5.1, 7.1), stored per protocol as the playback quality is
(`output_codec`, `models/player_protocol.py:517`). Off is the default. A protocol can give
another default, as it does for the playback quality (`default_playback_quality`, `:434`). It is
a new stored value, so there is no migration step.

**One helper answers "which layout does this player take now".** The format choices and the
buffer both ask it, so they cannot disagree. It returns the layout of the setting when the
entries of the codec the stream goes out in list that many channels, and stereo otherwise. So
MP3 and AAC stay stereo without a rule of their own: their entries list two. In step 1 it
answers for a player that plays its own queue. A universal group lists stereo formats
(`providers/universal_group/player.py:112`) and mixes in a stereo format of its own (`:326`), so
its members get stereo without a rule. A protocol that syncs natively
(`PlayerFeature.SET_MEMBERS`) gets its layout honoured from step 4 on; until then it gets stereo.
That keeps a stream from going on in six channels after a stereo member joins.

**Folding down keeps today's level.** FFmpeg scales its downmix only when the output is an
integer format (measured). Today every fold happens at decode into an integer format; with a wide
buffer it moves to where the buffer is read, often into float. So every fold to a narrower
layout uses explicit clip-safe coefficients (`aresample=ochl=…:rematrix_maxval=1`), in
`_get_channel_conform_filter` (`helpers/ffmpeg.py:982`). This also repairs a level error that
exists today for multi-channel DSD, which already folds in float (`helpers/audio.py:756-762`).

**The audio buffer.** The buffer of a track holds the source's channels in the nearest width (a
quad file in a 5.1 buffer), but never more than the player of its queue takes. A buffer is always
made for a queue item (`_get_audio_buffer`, `controllers/streams/audio.py:4291`, is the only
caller of `AudioBuffer.get_buffer`), so the player is known. For every other queue the buffer
stays stereo: memory and behaviour do not change there.

- A buffer is reused through `streamdetails.buffer` when it is valid for the position
  (`controllers/streams/audio_buffer.py:630-672`). The width it was made for joins that check, so
  a track preloaded in one width is not played in another.
- A 5.1 buffer is three times a stereo one. The byte bound of DSD buffers
  (`audio_buffer.py:1100`, `DSD_BUFFER_MAX_BYTES` in `controllers/streams/constants.py:92`) also
  applies to a wide buffer. On the balanced setting that keeps about 155 seconds of 5.1 at 48 kHz
  and about 55 seconds at 96 kHz.

**The format of an item and of the flow stream.** `select_pcm_format`, `select_flow_pcm_format`
and `_select_audio_source_pcm_format` (`controllers/streams/audio.py:1507,1552,5540`) give a
surround player its own layout, for every source. A stereo track is widened where it is read from
the buffer: `AudioBuffer.get_stream` (`controllers/streams/audio_buffer.py:435`), whose one
caller is `get_queue_item_stream` (`controllers/streams/audio.py:1896`). Every playback read goes
through it, so a mixed queue never changes format. The dynamic volume normalisation runs ahead of
that read, as a gain stage on the buffer's own audio (`controllers/streams/item_gain.py:134`,
applied at `audio_buffer.py:388`); it works for any channel count (`item_gain.py:193-203`,
verified). When the output codec cannot carry the layout, the helper answers stereo, so nothing
is folded inside an encoder.

**Crossfade, smart fades and overlays.** They mix in the format of the stream, and the filters
they use keep the channels (measured, except `rubberband`, which the test machine's FFmpeg
lacks). The analysis for smart fades averages all channels to mono
(`providers/smart_fades/helpers.py:150`). An overlay no longer forces stereo for a surround
player (`controllers/streams/audio.py:1548`); it lands on the front pair, a mono one duplicated
to stereo first. The processor load of a crossfade is about three times that of stereo.

**The output to the player.** `_output_format` (`controllers/streams/audio.py:5455`, reached
from `get_output_format` and `item_output_format`) returns the channel count of the player's
layout.

- FLAC, WAV and raw PCM carry the layout when the player's table says so. MP3 and AAC stay
  stereo.
- The output channels setting (stereo, left, right, mono; `constants.py:560`) is not offered for
  a player with surround output on, and a value stored earlier is ignored: `get_player_output_plan`
  (`controllers/streams/audio.py:1347-1375`) would fold the stream with it otherwise. That
  function also picks the channel of a speaker of a combined set and splits the bass for a
  subwoofer (`:1376`); step 1 leaves both as they are.
- The server writes the header of every WAV output itself (`create_streaming_wave_header`,
  `helpers/audio.py:202`; called from `helpers/ffmpeg.py:565`,
  `controllers/streams/file_stream.py:283`, `live_sources.py:94` and
  `live_announcements.py:217`). It is the plain 44-byte header on purpose: a Sonos rejects the
  extensible one (`helpers/ffmpeg.py:560`). A plain header has no channel mask, so a stream of
  more than two channels gets the extensible form with the mask of its layout, and stereo keeps
  the plain one. `WAVE_HEADER_SIZE` (`helpers/audio.py:55`) sizes a file delivery
  (`file_stream.py:46`) and follows the form.
- A provider that pulls PCM (`streams.get_stream`, `controllers/streams/controller.py:1232`)
  takes the channel count of the helper into the format it passes, as it passes rate and depth
  today.
- The announcement route takes its codec from the URL (`controllers/streams/controller.py:1155`)
  and every announcement is decoded to one stereo format (`ANNOUNCEMENT_PCM_FORMAT`,
  `controllers/streams/announcements.py:34`). For a surround player the route takes the layout,
  with the announcement on the front pair. A live announcement keeps the one or two channels its
  sender gave it (`controllers/streams/live_announcements.py:67`).

**DSP on a surround stream** (`helpers/dsp.py`).
- The preamp per channel builds `pan=stereo|…` (`:107`), which would fold a surround stream back
  to stereo. It becomes a pan in the layout of the stream that leaves the other channels alone.
- A band of the equaliser set to front left or right keeps working: FFmpeg addresses the channel
  by name (`:111`).
- Balance, stereo width and crossfeed already apply to a two-channel stream only (`:197`, `:254`,
  `:263`). Convolution (`:271`) loses the other four channels (measured), so it is skipped too.
  The DSP page says so on these four filters.
- Gain, tone, high and low pass, bands for all channels, compressor and limiter run on every
  channel, the LFE included. A high pass at 80 Hz therefore empties the LFE channel. That is
  accepted until step 6 and said in the docs.

**Loudness and analysis.** Analysis gets its audio in four ways, all through
`_start_analysis_on_providers` (`controllers/streams/audio_analysis.py:2001`; called at `:519`,
`:1801`, `:2117` and `:2458`). Today they disagree for a surround file: playback measures the
stereo downmix, the background scan all channels (`:1795-1799`). From step 1 every analysis
provider gets the stereo downmix, folded once in that shared place, and the background scan asks
for stereo at decode.

- A stereo player keeps the level it has today. A surround player uses the same value and can
  come out a little louder than the target.
- The audio fingerprint lookup refuses more than two channels
  (`providers/acoustid_lookup/provider.py:370`); with the fold it keeps working.
- Values the background scan stored earlier stay as they are. The loudness provider can
  re-measure everything through its version number (`providers/loudness_analysis/provider.py:84`);
  that is not done.

**What a player reports.** A surround source on a player with the same layout can be reported as
bit perfect (`_is_bit_perfect`, `controllers/streams/audio_processing.py:848`, compares channel
counts). A stereo source on a surround stream is not.

**What it leaves alone.** The pacing on the stream endpoints
(`controllers/streams/constants.py:130`), the filesystem-only background analysis
(`controllers/streams/audio_analysis.py:1676`) and the rule that decoded audio is never written
to disk. No stored data changes; the surround output setting is a new value.

**For provider authors.** A surround player in `_demo_player_provider`, and a paragraph in
`DEVELOPMENT.md`: list the channel counts in the playable formats, play the server's stream,
expect one fixed format in FLAC order for everything from the queue once the user turned
surround output on, with stereo sources on the front pair.

**What the community provider then does.** It lists six or eight channels in its playable
formats and plays the server's stream for every source, as it does for stereo today
(`resolve_stream_url`, decoded by its own FFmpeg). Its own file reading goes, and it no longer
needs a layout setting of its own. Its channel map setting stays, as the wiring of the sound
card.

**Pull requests.** Three, in this order:
1. Folding down at one level in every format, and analysis on the stereo downmix. No player
   lists anything yet; a stereo source is untouched and a multi-channel DSD source gets the
   right level.
2. The core: the channel counts in the playable formats, the setting, the helper, the buffer
   width, the format choices, the output, the DSP fixes. It does nothing until a provider lists
   more than two channels and the user turns the setting on.
3. The demo surround player and the text for provider authors.

Size: large, most of it tests. Files: `controllers/streams/audio.py`, `audio_buffer.py`,
`audio_analysis.py`, `controller.py`, `helpers/audio.py`, `helpers/ffmpeg.py`, `helpers/dsp.py`,
`models/player_protocol.py`, `controllers/config/players.py`, the demo provider, and one line of
text on the DSP page in the frontend.

**Verification.** A test file with a different tone per channel goes through the item route, the
flow route and the PCM route; each tone is found on its own channel, for FLAC, WAV and PCM, with
crossfade on and off. The same file to a stereo player gives the level it gives today, in integer
and in float. A stereo source to a stereo player is unchanged byte for byte. In the lab: the demo
surround player fetches a 5.1 track and a stereo track in one queue.

## Step 2: the upmixer

A select "Stereo sources" on a player with surround output on, a new stored value per protocol
(new data, so no migration step):

- **Front speakers only** (default): what step 1 does.
- **All speakers**: left and right also on the surrounds
  (`pan=5.1|FL=FL|FR=FR|FC=0*FL|LFE=0*FL|BL=FL|BR=FR`). No delay, no change to the signal.
- **Surround**: FFmpeg's `surround` filter, which moves what left and right share to the centre
  and what is out of phase to the surrounds.

Measured for `surround` (stereo to 5.1, at 48 and 96 kHz):
- It looks ahead half its window: 2048 samples, 43 ms at 48 kHz. With
  `apad=pad_len=2048,surround=chl_out=5.1:lfe=0,atrim=start_sample=2048` the output lines up with
  the input to the sample and keeps its full length, so a group stays in sync and a track keeps
  its last 43 ms.
- It runs at more than 100 times real time on one core of the test machine.
- It lowers the level by 1 to 3 dB, depending on the content.
- By default it copies the bass into the LFE channel while the speakers keep it. A receiver that
  does its own bass management then plays it twice. So the upmix runs with `lfe=0`: the LFE
  channel stays empty for a stereo source.
- A track that is read in two parts (after a seek, and where a smart fade hands over to the rest
  of the track) differs from one continuous run for about 43 ms around the cut. Accepted.

**Where it runs.** Where a stereo or mono item is read from the buffer into the wide format
(`AudioBuffer.get_stream`, `controllers/streams/audio_buffer.py:435`), after the volume
normalisation of that item: the dynamic gain has run on the buffer's audio by then, and the fixed
gain and the limiter are filters of this same read (`_prepare_volume_normalization`,
`controllers/streams/audio.py:3650`) that come before the upmix. Only there is the channel count
of the item known: the flow stream behind it carries stereo and surround tracks in one format.
The upmix takes the place of the plain widening for that read; FFmpeg's own conversion runs ahead
of the other filters (`helpers/ffmpeg.py:848-851`) and must not come first. A source with three
or more channels is never upmixed.

Size: small to medium. `controllers/streams/audio.py`, `audio_buffer.py`,
`controllers/config/players.py`, tests on what each channel carries.

**Not in this step.** The upmixer of a receiver itself (Dolby Surround, DTS Neural:X) only works
on a two-channel signal, so it never engages on a fixed 5.1 stream. A fourth choice "send stereo
as stereo" would need a stream that changes format between tracks, which costs gapless playback
and crossfade across such a change. It is left out until someone asks.

## Step 3: the first providers: MPD, DLNA and RAAT

What can feed an AV receiver or a surround sound card, checked in source code and manuals:

| Route | Verdict |
|---|---|
| The receiver's own network input | Stereo. Denon, Marantz and Yamaha document two channels for FLAC and WAV; Sonos documents mono or stereo files |
| squeezelite | Stereo from end to end (`squeezelite.h:450`, `BYTES_PER_FRAME 8`); a 5.1 FLAC plays its first two channels |
| AirPlay, also to an Apple TV | Stereo |
| Chromecast | Google documents surround only as AC-3 or E-AC-3 passthrough, which is lossy |
| Sonos | Stereo for everything Music Assistant sends it today; see the research on Sonos below |
| A small computer on an HDMI input, with MPD | Works once Music Assistant sends 6-channel WAV: MPD takes up to 8 channels and puts FLAC order into the order of the sound device. No sync with other rooms |
| The same, with a software DLNA renderer (Kodi, upmpdcli) | Expected to work, not verified |
| A RAAT endpoint (a Roon Ready device or Roon Bridge), through the community provider | The endpoint lists the formats it takes with their channel counts; the provider keeps the stereo ones today. Not verified on a device: that it lists six or eight channels, and its channel order |
| The same computer, with the Local Audio app (sendspin-cpp-cli) | Step 5 |
| The same, with Snapcast | Possible in the library, but every client of a stream gets the same format |

So this step lists six and eight channels in the playable formats of these providers. The
setting of step 1 then shows up on their players, off by default.

- **MPD** is offered WAV and MP3 (`providers/mpd/player.py:128-132`: FLAC does not work there
  for an endless stream), and its default playback quality is the compressed one (`:135`). MP3
  stays stereo, so surround needs the uncompressed level; the description of the setting says
  so. To verify on a real MPD: that it reads the WAV header of step 1 from an endless HTTP
  stream, and the channel order on an HDMI output.
- **DLNA** uses the default table (WAV, FLAC and MP3), so WAV and FLAC list the wide counts. A
  receiver or television that plays stereo only is not affected while the setting is off.
- **RAAT** (`marcelveldt/ma-provider-raat`, in the community catalog): the endpoint reports
  every format as sample rate, bit depth and channel count (`raat/device.py:141`). The provider
  keeps the stereo ones (`raat/device.py:54`, `raat/bridge.py:86`, `raat/player.py:191`) and
  pulls PCM from the server (`raat/player.py:347`). It passes the channel counts on in its table
  and asks for the layout the helper gives.

Size: small per provider. Another provider follows when someone shows a device that plays it.

## Step 4: Sendspin sessions and combined surround sets

Builds on the combined sets of the multi-channel players epic (#484). The stereo pair and the
sets with a subwoofer have landed: a set is stereo, 2.1 or 1.1
(`providers/sendspin/multi_channel.py:83`).

Verified today:
- The session is stereo: one builder sets two channels (`_session_pcm_formats`,
  `providers/sendspin/playback.py:3058`; the defaults at `:55-66`). Frame sizes, durations,
  silence and the history take the channel count from the format (`:139`, `:985`, `:2989`).
- The session pulls its audio from the server in the session format (`streams.get_stream`,
  `:1329-1336`).
- A member that needs DSP, a channel or a crossover gets a pipeline of its own
  (`_read_pipeline_config`, `:2114`); the others share one. A pipeline takes and gives the
  session format (`_create_member_ffmpeg`, `:2381`), so a speaker of a set gets its one channel
  as two.
- A speaker of a set gets its channel as a pan of the stereo signal
  (`controllers/streams/audio.py:1347-1375`). The mapping knows front left, front right, and the
  sum of both for a centre and a subwoofer (`SPEAKER_CHANNEL_OUTPUT`, `:268`). A subwoofer gets
  that sum through a low pass and the other speakers a high pass (`:1376`).
- The stored record of a speaker takes any `SpeakerChannel` (`multi_channel.py:190`), and the
  models already hold 5.1, 7.1 and every speaker position (models `enums.py:526-578`).
- While a main speaker of a set is away, every other main speaker plays the full stereo signal
  (`_current_channels`, `multi_channel.py:684`).
- What goes over the wire is chosen per client from the formats it offers (`_session_format`,
  `providers/sendspin/player.py:2835`), and aiosendspin converts the session audio per client.
  Nothing is missing in the Sendspin spec or in aiosendspin for this step: each speaker still
  receives mono or stereo.

What changes:
- **The session takes the width of its widest member.** A combined 5.1 set takes 5.1; a session
  without such a member stays stereo and is not touched.
- **Every member converts from the session.** A stereo member gets the downmix (shared by all
  stereo members without DSP), a speaker of a set gets its own channel. What goes over the wire
  per member stays stereo, so aiosendspin does not change. The pipeline of a member gives the
  member's own format instead of the session's (`playback.py:2381`); the push and the backfill
  of a member that joins assume one format for all today (`:1687`, `:1946`).
- **Members through a bridge** (AirPlay, Cast, squeezelite: `providers/sendspin/bridge_role.py:41`,
  two channels) are stereo members, and so are the synchronizer and the visualizer
  (`synchronizer_role.py:32`, `bridge_role.py:419`).
- **A channel for every speaker.** The mapping and the pan cover every `SpeakerChannel` and read
  the channel of a wide session instead of a mix of left and right. The downmix that runs ahead
  of the other filters (`helpers/ffmpeg.py:848`) must not run when a pan picks a channel.
- **A set with fewer speakers than the source has channels** (4.0, 3.0, 2.1): the session is
  folded into the layout of the set first, then each speaker takes its channel.
- **More layouts to combine**: the table of layouts (`multi_channel.py:83`), the text that lists
  them (`providers/sendspin/provider.py:1229`) and the compose dialog grow with centre, surround
  and side speakers.
- **Stereo sources** follow the select of step 2, set on the combined player.
- **Groups**: a protocol that syncs natively now gets its layout honoured, and a change of members
  restarts the stream when the width changes. The universal group gets the same rule: a wide
  session, a conversion per member.

To decide with the maintainer at the start of this step:
- What the other speakers play when one speaker of a surround set is away. Today they all play
  the full stereo signal.
- How the LFE channel and the crossover of a subwoofer combine. Today the subwoofer gets the bass
  of left and right; a surround source brings an LFE channel of its own, which is played 10 dB
  louder than the others by convention.

## Step 5: a Sendspin player that plays surround itself

For a computer with a surround sound card, or on an HDMI input of a receiver, in sync with the
rest of the house. This is the Local Audio app.

- **The spec** lets a player offer one to eight channels per format, one or two for Opus
  (Sendspin/spec#350, merged 2026-12-02). The channel order is fixed for the source role only,
  as FLAC order. The stream of a player has no fixed order on purpose: a player says which
  speakers it drives through its multichannel group, one to eight of them "in the order of the
  channels in its stream" (Sendspin/spec#365, merged 2026-12-02).
- **aiosendspin** encodes one to eight channels in PCM and FLAC, per client
  (`server/roles/player/capabilities.py:16,22`). Opus is mono or stereo (`:51`). It refuses a
  multichannel group with more speakers than any format of the player has channels
  (`server/roles/player/v1.py:612`).
- **sendspin-cpp** takes up to eight channels (`src/protocol_messages.h:571`) and hands the
  audio on in stream order. Storing a multichannel group on the player is open
  (Sendspin/sendspin-cpp#310).
- **The client** (`Sendspin/sendspin-cpp-cli`) offers one channel count: two whenever the device
  takes two (`src/supported_formats.cpp:50-59`), so a normal sound card never offers six. It has
  no channel map. ALSA orders 5.1 differently from FLAC, so without a map the centre and LFE swap
  places with the surrounds. The Local Audio app (`music-assistant/local-audio-addon`, 0.3.4) has
  no option for the format, plays through the audio server of Home Assistant and pins the client
  at v1.0.1.
- **Music Assistant**: the Sendspin player lists the channel counts its client offers in its
  playable formats (`providers/sendspin/player.py:510`; the wire format already carries the
  client's count, `:2835`), and its member pipeline of step 4 hands over the full width. A client
  that reports a set with more than one speaker is refused today
  (`providers/sendspin/provider.py:2765`). That report is how a client says which of its outputs
  plays which channel, so this step accepts it.
- **Until then**: a device that presents one Sendspin client per output of its sound card, with
  those clients combined into a surround set of step 4, plays surround without any of the above.
  Roundabout, but a way to test.

## Step 6: DSP per channel

Level, distance and equaliser per centre, surround and subwoofer, bass management, and
convolution with an impulse response per channel. The DSP model knows three channels today: all,
front left, front right (models `dsp.py:14-19`). An unknown channel name is read as "all
channels" there, so a client with an older models version would apply a centre-only setting to
every channel. This step touches stored DSP settings; how existing ones are carried over is
decided with the maintainer when the step starts.

## Research: Atmos from Tidal

What Tidal delivers for an Atmos track, and whether using it fits the usage policy. A finding for
the maintainer, not a build step. Until then `providers/tidal/streaming.py:165` stays as it is.

## Research: surround on Sonos

Sonos documents mono and stereo for the files it plays, and Music Assistant offers it WAV, FLAC
and MP3 (`providers/sonos/player.py:404`). Its home theater speakers (Arc, Beam) do play
surround as Dolby Digital Plus, which is how a streaming service delivers Atmos to them. FFmpeg
has an encoder for 5.1 in that codec (`eac3`, lossy, present in FFmpeg 9.0.2 on the test
machine). Whether a Sonos speaker takes such a stream from Music Assistant is not known: it needs
a test on an Arc or a Beam. In the playable formats it would be an entry in that codec with six
channels. A finding for the maintainer, not a build step.

## Kept open

- Three widths (stereo, 5.1, 7.1) cover every layout of `ChannelLayout`. Height channels do not
  fit in eight channels; they would need a layout on `AudioFormat`, which nothing here rules out.
- A layout in a setting or in the API is a `ChannelLayout` and a channel is a `SpeakerChannel`,
  never a filter string. Only the playable formats count channels, as `AudioFormat` does.
- The layout a player gets its stream in is separate from the layout of its speakers.
- A stream that follows the channel count of the source (step 2, "not in this step") stays
  possible: it is a choice per player on top of the fixed layout.
- The playable formats can later hold codecs a player decodes itself (DSD, Dolby Digital Plus
  with Atmos), handed over without decoding. That passthrough is a story of its own.

## Verification

- Step 1 and 2: unit tests on the format choices, the fold and the DSP filters at 5.1 and 7.1,
  and the per-channel tone test through every route, with a stereo player as the negative
  control.
- Step 3: a real MPD on an HDMI output and a RAAT endpoint with more than two outputs, tested by
  the maintainer on his own equipment.
- Step 4: the end-to-end lab with virtual Sendspin clients that record what they get, as for the
  stereo pair: a tone per channel, each found at its own speaker, alone and in a group with a
  stereo player.
- Step 5: the Local Audio app on a device with a 6-channel output.
