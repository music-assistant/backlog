# Multi-channel audio: surround sources on players that can play them

Status: decided with the maintainer on 2026-11-20, revised with him on 2026-12-11 and
2026-12-22. Story: #494.
Owner: Marcel van der Veldt. This is the technical companion of the story on the project board,
written so it can be fed to an agent for implementation.

No step is built yet (2026-12-22). Each step has an issue of its own: #563 (step 1), #564
(step 2), #565 (step 3), #566 (step 4), #567 (step 5), #568 (step 6), #569 (the Tidal research)
and #570 (the docs). Step 5 has three more: #712 (sendspin-cpp and its command line player),
#713 (the Python client of aiosendspin and a test through the server) and #716 (the Local Audio
app). A speaker of a combined player that plays both front channels is #717, which needed none
of the steps and is built (music-assistant/server#9262, music-assistant/frontend#3734).

Claims marked "verified" were checked on server `dev` at `5074526f9` (2026-12-21), models
`1.1.270` and aiosendspin `14.0.0` (the versions that server pins), the Sendspin spec `main` at
`a03a81e`, sendspin-cpp `main` at `6702322`, sendspin-cpp-cli `main` at `715f988` and the
community RAAT provider (`marcelveldt/ma-provider-raat`) `main` at `6bdc048`. "Measured" means
run with FFmpeg 9.0.2 on synthetic audio with a different tone per channel. Paths are relative to
`music_assistant/` in the server unless they name another repository. The server moves fast: when
a line number no longer fits, find the code by the name given with it. A second reviewer checked
the design of steps 1 to 4 against the code on 2026-11-20; what it found is worked in.

Words: multi-channel is the name of the feature and the word in code, the API and the UI, next
to a channel count, a `ChannelLayout` and a `SpeakerChannel`. Surround is shorthand, in this
plan and in the user docs, for audio with more than two channels (5.1 or 7.1). It is not a name
in code: a stereo pair is a multi-channel player too, so multi-channel alone does not say "more
than two channels".

## Problem

Music Assistant plays every source as stereo.

- A source with more than two channels is mixed down at the first decode:
  `helpers/audio.py:784,790` (`decoded_pcm_format`, `channels=min(arriving.channels, 2)`), which
  sets the format of the audio buffer. The same cap sits on the format of one item
  (`select_pcm_format`, `controllers/streams/audio.py:1788`, and `:1791` for crossfade and
  overlays), of the flow stream (`select_flow_pcm_format`, `:1868`), of live sources
  (`_select_audio_source_pcm_format`, `:6114`) and of the output to a player (`_output_format`,
  `:5834`: one or two channels). Verified.
- No player can say that it plays more than two channels. A protocol declares the codecs it
  plays, each with its sample rates, bit depths and ways of delivery (`PlayableFormat`,
  `models/player_protocol.py:159`; `playable_formats`, `:461`), and no channel count. Verified.
- So a 5.1 album plays as stereo on a surround sound card or an AV receiver. A community provider
  (music-assistant/community-catalog#46) works around it by reading a multi-channel local file
  from disk itself. That only works for local files and skips DSP, volume normalisation,
  crossfade and gapless playback.
- Users ask for it: music-assistant/support#5197 (16 votes) and music-assistant/support#4732
  (8 votes). An earlier attempt inside the old local audio provider, music-assistant/server#4919,
  was closed when that provider was retired (music-assistant/server#5965).

## Concept

A provider says how many channels its player takes, the user chooses 5.1 or 7.1 as the output
of that player, and the player gets every stream in that layout.

- The channel counts are part of the playable formats of a player: each codec in that table lists
  the channel counts the player takes it in, two unless it says more. The same table already
  gives the codecs, sample rates and bit depths.
- A device says what it accepts, not which speakers hang on it: an HDMI output often takes eight
  channels with a 5.1 set behind it. So the user chooses. The setting "Output channel mode"
  (stereo, left, right or mono today) also offers 5.1 and 7.1 on a player whose table lists six
  or eight channels. Stereo stays the default: a player that lists nothing, or that is not set
  to 5.1 or 7.1, gets exactly what it gets today.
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

## Decisions (2026-11-20, revised 2026-12-11 and 2026-12-22)

1. General support for every player that can take surround: the core is general and a provider
   lists what its players take. This story concentrates on the whole core and on Sendspin
   (revised 2026-12-22). Once the core is in, any other provider can list surround for its
   players by itself, community providers included. That lets the community provider of
   music-assistant/community-catalog#46 stop reading files itself.
2. Sources: everything that already reports its channel count. Own files (`helpers/tags.py:803`),
   Plex (`providers/plex/__init__.py:1142`), Jellyfin (`providers/jellyfin/parsers.py:206`), Emby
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
6. Order of building (revised 2026-12-22): the core first (step 1), then Sendspin: the session
   part of step 4 and surround on one Sendspin player (step 5). RAAT follows
   Sendspin. Other players that may take surround, such as MPD and DLNA (the rest of step 3)
   and Sonos (research), are the very last step. The upmixer (step 2), the combined surround
   sets (the rest of step 4) and DSP per channel (step 6) depend on none of those players. The
   steps keep their numbers.
7. The channel counts a player takes are part of its playable formats, not a property of their
   own. One table then says which codecs carry surround to a player, and it can later hold codecs
   a player decodes itself.
8. Surround is a choice in the existing setting "Output channel mode" (revised 2026-12-22,
   proposed in the community thread on Discord): 5.1 and 7.1 next to stereo, left, right and
   mono, on every player whose table lists six or eight channels, with stereo as the default.
   The choices exclude each other, so one list holds them and surround gets no setting of its
   own. No provider builds one either.
9. Combining speakers into one multi-channel player stays a Sendspin feature (2026-12-22): the
   sets that exist for stereo and 2.1 grow to surround layouts in step 4. Other players do not
   get it.
10. A speaker of a combined player plays one or more channels (2026-12-22): a Sendspin client
    can drive more than one speaker, so a stereo speaker is the front pair next to a subwoofer.
    One or two channels per speaker need none of the steps and are built (#717); more than
    two come with the combined surround sets of step 4.

## What depends on what

- Step 1 comes first: every other step builds on its format choices, buffer and fold.
- Sendspin is next. A Sendspin player gets surround from step 4 on: until then step 1 keeps a
  protocol that syncs natively on stereo. Step 5 needs the session part of step 4 (the session
  takes the width of its widest member and every member converts from it), not the combined
  surround sets.
- Step 5 also needs a client that offers six or eight channels: sendspin-cpp-cli for real use,
  the Python client for tests. Both are listed under step 5.
- Steps 2 and 3 need step 1 only. The combined surround sets need the session part of step 4.
- RAAT through its Sendspin bridge needs steps 4 and 5 instead of step 3 (see step 3).
- A speaker of a combined player that plays both front channels (#717) needs no step: it stays
  inside the stereo pipeline. More than two channels on one speaker need the combined surround
  sets of step 4.
- Step 6 builds on step 1.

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

**The setting.** Surround is a choice in the setting "Output channel mode"
(`CONF_ENTRY_OUTPUT_CHANNELS`, `constants.py:566`, key `output_channels`; added to the settings
of a player in `controllers/config/players.py:1313`). Its choices today are stereo, left, right
and mono. A player whose table lists six or eight channels also gets the layouts the table
gives, 5.1 and 7.1, stored as the `ChannelLayout` values `5.1` and `7.1`, and shows the setting
as a normal one instead of an advanced one. Stereo stays the default. A protocol can give
another default, as it does for the playback quality (`default_playback_quality`,
`models/player_protocol.py:445`). The value is stored per protocol under the key it has today
(`get_output_channels`, `controllers/streams/audio.py:1700`), so there is no migration step.

That function falls back to the value of the player's own protocol, and a protocol that rides
on another one reads the value of that one. A 5.1 or 7.1 that reaches a protocol whose table
does not list that many channels counts as stereo. Whoever reads the setting today takes
every value but stereo as one channel: `_output_format` (`controllers/streams/audio.py:5834`)
and the squeezelite bridge (`providers/squeezelite/sendspin_bridge.py:1048-1056`). Both ask
the helper below instead. A combined set hides the setting
(`providers/sendspin/multi_channel.py:480`) and keeps doing so.

**One helper answers "which layout does this player take now".** The format choices and the
buffer both ask it, so they cannot disagree. It returns the layout of the setting when the
entries of the codec the stream goes out in list that many channels, and stereo otherwise. So
MP3 and AAC stay stereo without a rule of their own: their entries list two. In step 1 it
answers for a player that plays its own queue. A queue id is not a player id: the helper finds
the player of a queue through `player_id_for` and the queue of a player through `queue_id_for`
(`controllers/player_queues/controller.py:516,499`), never by using one id as the other. A
universal group lists stereo formats (`providers/universal_group/player.py:112`) and mixes in a
stereo format of its own (`:330`), so its members get stereo without a rule. A protocol that
syncs natively
(`PlayerFeature.SET_MEMBERS`) gets its layout honoured from step 4 on; until then it gets stereo.
That keeps a stream from going on in six channels after a stereo member joins.

**Folding down keeps today's level.** FFmpeg scales its downmix only when the output is an
integer format (measured). Today every fold happens at decode into an integer format; with a wide
buffer it moves to where the buffer is read, often into float. So every fold to a narrower
layout uses explicit clip-safe coefficients (`aresample=ochl=…:rematrix_maxval=1`), in
`_get_channel_conform_filter` (`helpers/ffmpeg.py:997`). This also repairs a level error that
exists today for multi-channel DSD, which already folds in float (`helpers/audio.py:775-785`).

**The audio buffer.** The buffer of a track holds the source's channels in the nearest width (a
quad file in a 5.1 buffer), but never more than the player of its queue takes. A buffer is always
made for a queue item (`_get_audio_buffer`, `controllers/streams/audio.py:4486`, is the only
caller of `AudioBuffer.get_buffer`), so the queue is known (`queue_item.queue_id`); the player
is the one `player_id_for` gives for that queue. For every other queue the buffer stays stereo:
memory and behaviour do not change there.

- A buffer is reused through `streamdetails.buffer` when it is valid for the position
  (`AudioBuffer.get_buffer`, `controllers/streams/audio_buffer.py:642-684`). The width it was
  made for joins that check, so a track preloaded in one width is not played in another.
- A buffer holds the decoded source in its own sample format (`_buffer_pcm_format`,
  `audio_buffer.py:1169`, which is `decoded_pcm_format`): 16-bit and 24-bit sources as 16-bit
  and packed 24-bit integer, any other depth as 32-bit, DSD as 32-bit float. A 5.1 buffer is
  three times a stereo one. Today a byte bound applies to DSD buffers only (`_new_buffer`,
  `audio_buffer.py:1112-1115`, `DSD_BUFFER_MAX_BYTES` in `controllers/streams/constants.py:97`);
  step 1 applies it to a wide buffer too. On the balanced setting (128 MiB, next to a bound of 300
  seconds) that keeps, of 5.1: about 233 seconds at 48 kHz in 16-bit, 155 seconds at 48 kHz and
  78 seconds at 96 kHz in 24-bit, and 116 seconds at 48 kHz in 32-bit.

**The format of an item and of the flow stream.** `select_pcm_format`, `select_flow_pcm_format`
and `_select_audio_source_pcm_format` (`controllers/streams/audio.py:1746,1794,6070`) give a
surround player its own layout, for every source. A stereo track is widened where it is read from
the buffer: `AudioBuffer.get_stream` (`controllers/streams/audio_buffer.py:447`), whose one
caller is `get_queue_item_stream` (`controllers/streams/audio.py:2151`). Every playback read goes
through it, so a mixed queue never changes format. The dynamic volume normalisation runs ahead of
that read, as a gain stage on the buffer's own audio (`GainStage`,
`controllers/streams/item_gain.py:134`, applied at `audio_buffer.py:408`); it works for any
channel count (`item_gain.py:193-203`, verified). When the output codec cannot carry the layout,
the helper answers stereo, so nothing is folded inside an encoder.

**Crossfade, smart fades and overlays.** They mix in the format of the stream, and the filters
they use keep the channels (measured, except `rubberband`, which the test machine's FFmpeg
lacks). The analysis for smart fades averages all channels to mono
(`providers/smart_fades/helpers.py:150`). An overlay no longer forces stereo for a surround
player (`controllers/streams/audio.py:1791`); it lands on the front pair, a mono one duplicated
to stereo first. The processor load of a crossfade is about three times that of stereo.

**The output to the player.** `_output_format` (`controllers/streams/audio.py:5779`, reached
from `get_output_format` and `item_output_format`) returns the channel count of the player's
layout.

- FLAC, WAV and raw PCM carry the layout when the player's table says so. MP3 and AAC stay
  stereo.
- `get_player_output_plan` (`controllers/streams/audio.py:1583-1609`) builds a pan from the
  setting for left, right and mono. For 5.1 and 7.1 it builds none: the stream keeps its
  layout. That function also picks the channel of a speaker of a combined set and splits the
  bass for a subwoofer (`:1612-1617`); step 1 leaves both as they are.
- The server writes the header of every WAV output itself (`create_streaming_wave_header`,
  `helpers/audio.py:204`; called from `helpers/ffmpeg.py:583`,
  `controllers/streams/file_stream.py:296`, `live_sources.py:96` and
  `live_announcements.py:220`). It is the plain 44-byte header on purpose: a Sonos rejects the
  extensible one (`helpers/ffmpeg.py:578`). A plain header has no channel mask, so a stream of
  more than two channels gets the extensible form with the mask of its layout, and stereo keeps
  the plain one. `WAVE_HEADER_SIZE` (`helpers/audio.py:55`) sizes a file delivery
  (`file_stream.py:46`) and follows the form.
- A provider that pulls PCM (`streams.get_stream`, `controllers/streams/controller.py:1263`)
  takes the channel count of the helper into the format it passes, as it passes rate and depth
  today.
- The announcement route takes its codec from the URL (`serve_announcement_stream`,
  `controllers/streams/controller.py:1185`) and every announcement is decoded to one stereo
  format (`ANNOUNCEMENT_PCM_FORMAT`,
  `controllers/streams/announcements.py:34`). For a surround player the route takes the layout,
  with the announcement on the front pair. A live announcement keeps the one or two channels its
  sender gave it (`controllers/streams/live_announcements.py:67`).

**DSP on a surround stream** (`helpers/dsp.py`).
- The preamp per channel builds `pan=stereo|…` (`:121`), which would fold a surround stream back
  to stereo. It becomes a pan in the layout of the stream that leaves the other channels alone.
- A band of the equaliser set to front left or right keeps working: FFmpeg addresses the channel
  by name (`:127`).
- Balance, stereo width and crossfeed already apply to a two-channel stream only (`:207`, `:265`,
  `:274`). Convolution (`:285`) loses the other four channels (measured), so it is skipped too.
  The DSP page says so on these four filters.
- Gain, tone, high and low pass, bands for all channels, compressor and the Safety Limiter run on
  every channel, the LFE included. A high pass at 80 Hz therefore empties the LFE channel. That is
  accepted until step 6 and said in the docs.
- The FFmpeg filters behind the other DSP filters: Transpose uses `rubberband` (`:224`), which is
  not in the measured table. The Safety Limiter uses `alimiter` (`:232`), which is. The Loudness
  filter is built in `get_player_output_plan` (`controllers/streams/audio.py:1540`) from
  `loudness_params` (`helpers/dsp_loudness.py`): `bass`, which is in the table, and `volume`,
  which is not.
- **The live DSP stage.** A stream that starts within five minutes of a DSP save of its player
  (`DSP_LIVE_AFTER_SAVE_SECONDS`, `controllers/streams/constants.py:232`), or that plays the
  Loudness filter, runs the player's DSP in a stage of its own (`get_live_dsp_stream`,
  `controllers/streams/audio.py:1068`). The stage is a `FilterHandover`
  (`helpers/filter_handover.py:50`), which swaps the filter chain while the audio plays, so a DSP
  change and a volume change under Loudness are heard without a restart. Its output keeps the
  channel count of its input, and it is only used for a float stream of two channels (`:1102`).
  As the stage is, a surround stream goes without it: a DSP change restarts playback, and the
  Loudness filter keeps the bass it started with until the next stream start.

**Loudness and analysis.** Analysis gets its audio in four ways, all through
`_start_analysis_on_providers` (`controllers/streams/audio_analysis.py:2002`; called at `:551`,
`:1790`, `:2118` and `:2459`). Today they disagree for a surround file: playback measures the
stereo downmix, the background scan all channels (`:1782-1788`). From step 1 every analysis
provider gets the stereo downmix, folded once in that shared place, and the background scan asks
for stereo at decode.

- A stereo player keeps the level it has today. A surround player uses the same value and can
  come out a little louder than the target.
- The audio fingerprint lookup refuses more than two channels
  (`providers/acoustid_lookup/provider.py:425`); with the fold it keeps working.
- Values the background scan stored earlier stay as they are. The loudness provider can
  re-measure everything through its version number (`providers/loudness_analysis/provider.py:84`);
  that is not done.

**What a player reports.** A surround source on a player with the same layout can be reported as
bit perfect (`_is_bit_perfect`, `controllers/streams/audio_processing.py:818`, compares channel
counts). A stereo source on a surround stream is not.

**What it leaves alone.** The pacing on the stream endpoints
(`controllers/streams/constants.py:140`), the filesystem-only background analysis
(`controllers/streams/audio_analysis.py:1665`) and the rule that decoded audio is never written
to disk. No stored data changes: the setting keeps its key and gets two new values.

**For provider authors.** A surround player in `_demo_player_provider`, and a paragraph in
`DEVELOPMENT.md`: list the channel counts in the playable formats, play the server's stream,
expect one fixed format in FLAC order for everything from the queue once the user chose 5.1
or 7.1, with stereo sources on the front pair.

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
   more than two channels and the user chooses 5.1 or 7.1.
3. The demo surround player and the text for provider authors.

Size: large, most of it tests. Files: `controllers/streams/audio.py`, `audio_buffer.py`,
`audio_analysis.py`, `controller.py`, `helpers/audio.py`, `helpers/ffmpeg.py`, `helpers/dsp.py`,
`helpers/filter_handover.py` (if the live DSP stage takes a surround stream),
`models/player_protocol.py`, `controllers/config/players.py`, the demo provider, and one line of
text on the DSP page in the frontend.

**Verification.** A test file with a different tone per channel goes through the item route, the
flow route and the PCM route; each tone is found on its own channel, for FLAC, WAV and PCM, with
crossfade on and off. The same file to a stereo player gives the level it gives today, in integer
and in float. A stereo source to a stereo player is unchanged byte for byte. In the lab: the demo
surround player fetches a 5.1 track and a stereo track in one queue.

To decide with the maintainer at the start of this step:
- Whether the live DSP stage takes a surround stream, or a surround stream goes without it.
  Without it, a DSP change on a surround player restarts playback, and its Loudness filter does
  not follow the volume while a stream plays.

## Step 2: the upmixer

A select "Stereo sources" on a player set to 5.1 or 7.1, a new stored value per protocol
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
(`AudioBuffer.get_stream`, `controllers/streams/audio_buffer.py:447`), after the volume
normalisation of that item: the dynamic gain has run on the buffer's audio by then, and the fixed
gain and the limiter are filters of this same read (`_prepare_volume_normalization`,
`controllers/streams/audio.py:3920`) that come before the upmix. Only there is the channel count
of the item known: the flow stream behind it carries stereo and surround tracks in one format.
The upmix takes the place of the plain widening for that read; FFmpeg's own conversion runs ahead
of the other filters (`helpers/ffmpeg.py:863-865`) and must not come first. A source with three
or more channels is never upmixed.

Size: small to medium. `controllers/streams/audio.py`, `audio_buffer.py`,
`controllers/config/players.py`, tests on what each channel carries.

**Not in this step.** The upmixer of a receiver itself (Dolby Surround, DTS Neural:X) only works
on a two-channel signal, so it never engages on a fixed 5.1 stream. A fourth choice "send stereo
as stereo" would need a stream that changes format between tracks, which costs gapless playback
and crossfade across such a change. It is left out until someone asks.

## Step 3: other providers: RAAT, MPD and DLNA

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
choices 5.1 and 7.1 of step 1 then show up on their players, with stereo as the default. RAAT
comes after Sendspin; MPD and DLNA are the last step of this plan.

- **MPD** is offered WAV and MP3 (`providers/mpd/player.py:130-133`: FLAC does not work there
  for an endless stream), and its default playback quality is the compressed one (`:136`). MP3
  stays stereo, so surround needs the uncompressed level; the description of the setting says
  so. To verify on a real MPD: that it reads the WAV header of step 1 from an endless HTTP
  stream, and the channel order on an HDMI output.
- **DLNA** uses the default table (WAV, FLAC and MP3), so WAV and FLAC list the wide counts. A
  receiver or television that plays stereo only is not affected while the setting stays on
  stereo.
- **RAAT** (`marcelveldt/ma-provider-raat`, in the community catalog): the endpoint reports
  every format as sample rate, bit depth and channel count (`raat/device.py:141`). The provider
  keeps the stereo ones (`raat/device.py:54`, `raat/bridge.py:88`, `raat/player.py:191`) and
  pulls PCM from the server (`raat/player.py:347`). It passes the channel counts on in its table
  and asks for the layout the helper gives.
- **RAAT through its Sendspin bridge**: every RAAT endpoint is also a Sendspin player through
  its bridge (`RaatBridgeManager.qualifies`, `raat/bridge.py:551`), which offers one fixed
  stereo format (`bridge_format`, `:82`). A bridge that offers a six-channel format of the
  endpoint gets surround as any Sendspin player of step 5, also in a group. The bridge role of
  the server carries two channels today (`BRIDGE_CHANNELS`, `providers/sendspin/bridge_role.py:45`;
  read in `providers/sendspin/playback.py:2668` and `provider.py:2584`). Whether RAAT takes its
  own stream, its bridge or both is decided when RAAT is picked up.

Size: small per provider. Another provider follows when someone shows a device that plays it.

## Step 4: Sendspin sessions and combined surround sets

Builds on the combined sets of the multi-channel players epic (#484). The stereo pair and the
sets with a subwoofer have landed: a set is stereo, 2.1 or 1.1
(`providers/sendspin/multi_channel.py:83`).

Verified today:
- The session is stereo: one builder sets two channels (`_session_pcm_formats`,
  `providers/sendspin/playback.py:3438`; the defaults at `:59-70`). Frame sizes, durations,
  silence and the history take the channel count from the format (`:155`, `:1119`, `:3283`).
- The session pulls its audio from the server in the session format (`streams.get_stream`,
  `:1476-1483`).
- A member that needs DSP, a channel or a crossover gets a pipeline of its own
  (`_read_pipeline_config`, `:2401`); so does a member whose DSP follows changes live in this
  session (`_has_dsp_stage`, `:3333`). The others share one. A pipeline takes and gives the
  session format, so a speaker of a set gets its one channel as two. `_create_member_ffmpeg`
  (`:2682`) takes the pipeline config and returns an `FFMpeg`, or a `FilterHandover` while the
  session follows DSP changes live or the member plays the Loudness filter; a `FilterHandover`
  always gives the channel count it takes.
- A speaker of a set gets its channel as a pan of the stereo signal
  (`get_player_output_plan`, `controllers/streams/audio.py:1583-1609`). The mapping knows front
  left, front right, and the sum of both for a centre and a subwoofer (`SPEAKER_CHANNEL_OUTPUT`,
  `:270`); any other channel falls back to the full stereo signal. The pan names `FL` and `FR`
  only.
- A subwoofer gets that sum through a low pass and the other speakers a high pass
  (`:1612-1617`, `_get_crossover_params`, `:5981`). Three settings of the set shape this: a high
  pass on the main speakers (on by default), the subwoofer's own crossover (off by default; when
  on, the subwoofer gets the full range) and a subwoofer level, capped at 0 dB.
- The stored record of a speaker takes any `SpeakerChannel` (`stored_speakers`,
  `multi_channel.py:190`), and the models already hold 5.1, 7.1 and every speaker position
  (models `enums.py:526-578`). A channel name the models do not know reads as
  `SpeakerChannel.UNKNOWN`.
- Every speaker of a set plays exactly one channel (`SetSpeaker.channel`, stored as
  `speaker_<n>_channel`). A centre and a subwoofer play the mono sum, so the main speaker of a
  1.1 set plays mono, also when it is a stereo device. The spec does let a player drive one to
  eight speakers of a multichannel group, in the order of the channels in its stream, when one of
  its formats has that many channels (Sendspin/spec, section 13).
- While a main speaker of a set is away, every other main speaker plays the full stereo signal
  (`_current_channels`, `multi_channel.py:688`). A main speaker is every speaker that is not the
  subwoofer. While the subwoofer is away, the main speakers keep their channels and play the full
  range.
- When the channels the speakers play change (a speaker leaves or comes back), the set applies it
  as a DSP change (`_on_speakers_changed`, `multi_channel.py:1032`, through
  `on_player_dsp_change`): a session that follows DSP changes live switches the speakers to their
  new channels without a gap, any other session restarts its stream.
- The layouts a set can have are one table, keyed by `ChannelLayout`, each with its channels in
  the order the speakers are numbered (`LAYOUT_CHANNELS`, `multi_channel.py:83`). The API serves
  it to the frontend (`players/multi_channel_layouts`, `controllers/players/multi_channel.py:118`),
  and the compose dialog (`MultiChannelPlayerDialog.vue` in music-assistant/frontend) builds its
  choices from it.
- One exact match gates everything a set does with its channels (`layout_of`,
  `multi_channel.py:177`): the channels of the speakers, sorted, must equal one entry of the
  table. Adding a speaker (`add_speaker`, `:306`), removing one (`remove_speaker`, `:333`),
  changing a channel (`_take_channel_settings`, `:602`) and recognising a set made elsewhere
  (`_find_reported_set`, `providers/sendspin/provider.py:2754`) all refuse or skip anything else.
- Speakers through a bridge (AirPlay, Cast, squeezelite) and web players can not be part of a
  set (`_multi_channel_refusal`, `provider.py:2920`).
- What goes over the wire is chosen per client from the formats it offers (`_session_format`,
  `providers/sendspin/player.py:2864`), and aiosendspin converts the session audio per client.
  Nothing is missing in the Sendspin spec or in aiosendspin for this step: each speaker still
  receives mono or stereo.

What changes:
- **The session takes the width of its widest member.** A combined 5.1 set takes 5.1; a session
  without such a member stays stereo and is not touched.
- **Every member converts from the session.** A stereo member gets the downmix (shared by all
  stereo members without DSP), a speaker of a set gets its own channel. What goes over the wire
  per member stays stereo, so aiosendspin does not change. The pipeline of a member gives the
  member's own format instead of the session's (`_create_member_ffmpeg`, `playback.py:2682`),
  both as an `FFMpeg` and as a `FilterHandover`; the push and the backfill of a member that joins
  assume one format for all today (`:1835`, `:2115`).
- **Members through a bridge** (AirPlay, Cast, squeezelite: `providers/sendspin/bridge_role.py:45`,
  two channels) are stereo members, and so are the synchronizer and the visualizer
  (`synchronizer_role.py:32`, `bridge_role.py:520`).
- **A channel for every speaker.** The mapping and the pan cover every `SpeakerChannel` and read
  the channel of a wide session instead of a mix of left and right. The downmix that runs ahead
  of the other filters (`helpers/ffmpeg.py:863-865`) must not run when a pan picks a channel.
- **A set with fewer speakers than the source has channels** (4.0, 3.0, 2.1): the session is
  folded into the layout of the set first, then each speaker takes its channel.
- **More layouts to combine**: the table of layouts (`multi_channel.py:83`) grows with centre,
  surround and side speakers. Because of the exact match, a set grows one speaker at a time only
  through layouts that are in the table. A set made elsewhere is recognised once the connected
  speakers that report it make up a layout (`_find_reported_set`); a speaker that connects later
  joins on its own only when the set with it makes up a layout again (`_add_reported_speaker`,
  `provider.py:2817`). The compose dialog follows the table; what needs new text: the fixed
  error text in `create_multi_channel_player`
  (`providers/sendspin/provider.py:1233`) and in `errors.multi_channel_channels` and the channel
  labels in `config_entries.speaker_channel` (`providers/sendspin/strings.json`), and in
  music-assistant/frontend the layout names (`src/helpers/players.ts:41-43`, `channel_layout` in
  `src/translations/en.json`) and the channel labels (`settings.multi_channel.channels` there).
- **Stereo sources** follow the select of step 2, set on the combined player.
- **Groups**: a protocol that syncs natively now gets its layout honoured, and a change of members
  restarts the stream when the width changes. The universal group gets the same rule: a wide
  session, a conversion per member.

To decide with the maintainer at the start of this step:
- What the other speakers play when one speaker of a surround set is away. Today every speaker
  but the subwoofer plays the full stereo signal as soon as one of them is away, so a missing
  surround speaker also puts the centre and the front pair on full stereo.
- How the LFE channel and the crossover of a subwoofer combine. Today the subwoofer gets the bass
  of left and right, through the crossover settings above; a surround source brings an LFE channel
  of its own, which is played 10 dB louder than the others by convention.
- Which layouts between stereo and the full surround sets go into the table, now that only a
  layout in the table lets a set grow or be recognised.

### A speaker that plays more than one channel

Decided with the maintainer on 2026-12-22 (decision 10), after the community thread asked for a
stereo amplifier as the front pair next to a subwoofer and surround speakers, and for three
stereo players that together play 5.1. It comes in two parts: one or two channels per speaker
are built, as #717, inside the stereo pipeline; more than two come with the combined surround
sets of this step.

The design:
- A speaker of a set holds a list of channels, one to eight, in the order of the channels in its
  stream (`SetSpeaker`). The layout of the set is every channel of all its speakers together,
  each channel once, looked up in `LAYOUT_CHANNELS` as today. A set keeps at least two speakers.
- A speaker gets no more channels than its client takes: one of its formats has that many
  channels. This is the rule of the spec, and aiosendspin raises when a group that breaks it is
  stored on a client (see step 5).
- The API takes one channel or a list of channels per speaker
  (`players/create_multi_channel_player` and `players/add_multi_channel_speaker`, and the two
  methods of the provider interface behind them). One channel keeps working. The API schema
  version stays as it is: only the bundled frontend calls these commands.
- The group stored on a speaker lists every channel it plays, in stream order, and a set that
  speakers report with more than one channel each is recognised.
- The channel setting of a speaker shows its channels as one choice, such as "Left + right".

Part one (#717), built in music-assistant/server#9262 and music-assistant/frontend#3734:
- Until part two a speaker holds one channel, or front left and front right; any other list is
  refused.
- A speaker that holds front left and front right gets the stereo signal as it is, through the
  crossover settings of the set when it has a subwoofer. `2.1` can then be two devices: a stereo
  speaker and a subwoofer.
- A new set of one speaker and a subwoofer plays the speaker in stereo when its client takes
  two-channel audio, and the mono sum when it takes one channel only.
- A speaker on front left and right is always streamed in a two-channel format, also when its
  client lists or asks for a one-channel format first. When the codec it is streamed in has no
  two-channel format, it gets the codec of its first two-channel format.
- A set keeps at least two speakers, so the subwoofer of a stereo speaker is not removed: the
  set is taken apart instead.
- Checked on real devices (2026-12-22): a Home Assistant Connect AUX-2 with a Home Assistant
  Voice PE as its subwoofer plays stereo, mono on Center and stereo again. Neither firmware
  stores a set yet, and a client that lists a one-channel format first ran in unit tests only.
- Sets that exist stay as they are stored (decided 2026-12-22): the main speaker of a `1.1` set
  keeps playing mono until the user picks "Left + right" in its channel setting.
- Stored data (decided 2026-12-22): `speaker_<n>_channel` keeps its name and holds a list. A
  single value, as 2.11 stored it, reads as a list of one. There is no migration step.

Part two, with this step: a speaker with more than two channels, such as a 5.1 player next to
separate rear speakers, gets a stream as wide as its list, with its channels in that order. It
needs the wide session of this step.

## Step 5: surround on one Sendspin player

For a computer with a surround sound card, or on an HDMI input of a receiver, in sync with the
rest of the house. This is the Local Audio app.

- **The spec** lets a player offer one to eight channels per format, one or two for Opus
  (Sendspin/spec#350, merged 2026-12-02). The channel order is fixed for the source role only,
  as FLAC order. The stream of a player has no fixed order on purpose: a player says which
  speakers it drives through its multichannel group, one to eight of them "in the order of the
  channels in its stream" (Sendspin/spec#365, merged 2026-12-02).
- **The spec on formats**: a server only sends a format the player listed, matched on codec,
  channels and sample rate, and on bit depth for PCM and FLAC; a player closes the connection on
  any other (Sendspin/spec#385). So a six-channel stream goes only to a player that lists six
  channels in that codec and rate.
- **The spec on switching**: a `'switch'` from one member of a multichannel group moves the
  group's available members together, as one client (Sendspin/spec#383).
- **aiosendspin** encodes one to eight channels in PCM and FLAC, per client
  (`server/roles/player/capabilities.py:16,22`). Opus is mono or stereo (`:51`). Storing a
  multichannel group of more than one speaker on a player raises a `ValueError` unless one of the
  player's formats has exactly as many channels as the group has speakers
  (`set_multichannel_group`, `server/roles/player/v1.py:610-624`). Measured on 14.0.0 with a
  tone per channel: the FLAC encoder and the PCM path of the server carry six channels, each
  in its place. No surround stream has gone through a whole session to a client yet (#713).
- **sendspin-cpp** takes up to eight channels (`src/protocol_messages.h:571`) and hands the
  audio on in stream order. Storing a multichannel group on the player is open
  (Sendspin/sendspin-cpp#310); a player with more than one output needs it to say which
  output plays which channel (#712).
- **The client** (`Sendspin/sendspin-cpp-cli`) offers one channel count: two whenever the device
  takes two (`advertised_channels`, `src/supported_formats.cpp:51-59`), so a normal sound card
  never offers six. It has no channel map. ALSA orders 5.1 differently from FLAC, so without a map
  the centre and LFE swap places with the surrounds. The Local Audio app
  (`music-assistant/local-audio-addon`, 0.3.4) has no option for the format, plays through the
  audio server of Home Assistant and pins the client at v1.0.1. This is the client real
  devices run (#712).
- **The Python client**, which the tests use (#713): the client side of aiosendspin refuses a
  stream with more than two channels (`PCMFormat`, `aiosendspin/client/models.py:136`, also on
  `main` at `76d2bdd`). The
  player built on it (`Sendspin/sendspin-python-cli`, `main` at `92a1d34`) offers one and two
  channels only (`sendspin/audio_devices.py:147,184`). The virtual clients of the end-to-end lab
  use the same client (`labctl/sendspin_client.py` in music-assistant/end-to-end-test-lab), so a
  test of this step with either needs that check widened to eight channels first.
- **Music Assistant**: the Sendspin player lists the channel counts its client offers in its
  playable formats (`providers/sendspin/player.py:510`; the wire format already carries the
  client's count, `_session_format`, `:2864`), and its member pipeline of step 4 hands over the
  full width. A client says which of its outputs plays which channel by reporting a multichannel
  group with more than one speaker on itself, so this step accepts such a report. Today:
  - A client in no set that reports such a group is skipped without a log line: no set is formed
    and it stays a player of its own (`_find_reported_set`, `providers/sendspin/provider.py:2779`).
  - A client that is a speaker of a set and reports another group gets the set's group of one
    speaker written back, at most once per connection (`_store_group`,
    `providers/sendspin/multi_channel.py:1007`, and `write_group`: the record of the set wins).
  - Writing a group goes through `_send_group` (`provider.py:2851`), which does not catch the
    `ValueError` aiosendspin raises for a group its formats do not fit. Music Assistant writes
    groups of one speaker only, which never raise it.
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
and MP3 (`providers/sonos/player.py:409`). Its home theater speakers (Arc, Beam) do play
surround as Dolby Digital Plus, which is how a streaming service delivers Atmos to them. FFmpeg
has an encoder for 5.1 in that codec (`eac3`, lossy, present in FFmpeg 9.0.2 on the test
machine). Whether a Sonos speaker takes such a stream from Music Assistant is not known: it needs
a test on an Arc or a Beam. In the playable formats it would be an entry in that codec with six
channels. A finding for the maintainer, not a build step.

The open draft music-assistant/server#8306 hands local E-AC-3 files to Sonos home theater
speakers without decoding them, as an option, and its author reports it playing on an Arc Ultra.
That is the hand-over without decoding named under "Kept open", not a stream Music Assistant
encodes, so the question of this section stays open.

## Kept open

- Three widths (stereo, 5.1, 7.1) cover every layout of `ChannelLayout`. Height channels do not
  fit in eight channels; they would need a layout on `AudioFormat`, which nothing here rules out.
- A layout in a setting or in the API is a `ChannelLayout` and a channel is a `SpeakerChannel`,
  never a filter string. Only the playable formats count channels, as `AudioFormat` does.
- The layout a player gets its stream in is separate from the layout of its speakers.
- A stream that follows the channel count of the source (step 2, "not in this step") stays
  possible: it is a choice per player on top of the fixed layout.
- The playable formats can later hold codecs a player decodes itself (DSD, Dolby Digital Plus
  with Atmos), handed over without decoding. That passthrough is a story of its own (#625).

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
