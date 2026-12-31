# Analysis worker: run audio analysis on a second machine

Status: decided with the maintainer on 2026-12-30, nothing built yet. Story: [backlog#796](https://github.com/music-assistant/backlog/issues/796). Owner: Marcel van der Veldt. This is the technical companion of the story, written so it can be fed to an agent for implementation.

Code references were checked on server `dev` of 2026-12-30 (`aa68cdc9e8`). Paths are relative to the MA server repository.

In this document the **server** is the main Music Assistant and the **worker** is a second Music Assistant process started in worker mode.

## 1. Problem

Smart Fades and Sonic Analysis run machine-learning models. They need a CPU with AVX2 or NEON and at least 4 GB of memory and 2 cores (6 GB and 4 cores recommended). Loading them costs about 250 MB of memory, and every Smart Fades track adds a peak of 210 to 350 MB for about half a minute. On a host that fails the hardware check they do not load at all. On a small host they compete with playback.

Requested in support discussions [7743](https://github.com/music-assistant/support/discussions/7743) and [5686](https://github.com/music-assistant/support/discussions/5686).

## 2. Solution

The Music Assistant image can start as an analysis worker on a stronger machine in the house. A worker has no library, no players and no normal web interface. It is paired with the server once and then connects to it by itself. The server hands it the audio it analyses anyway and stores the results exactly as if it had computed them itself.

What the user does:

1. Start the image on the other machine with one flag.
2. Open the worker's page, pick the server from the list it found on the network (or type its address) and send a pair request. The page shows a 6-digit code.
3. Open the server's settings, check the code and approve the request.

From then on a worker with a free place gets each track. Without one, the server analyses the track itself when it meets the requirements, and otherwise the track is analysed on a later play.

## 3. Rules that shape the design

Decided by the maintainer:

- It works for every audio analysis provider, future ones included, without code per provider.
- The server falls back to its own analysis when the host meets the requirements.
- The worker knows nothing about what it analyses: it gets a session and audio, and returns results.
- Only mono audio leaves the server, in one format for every provider and never above 48,000 Hz.
- One way to pair: a pair request from the worker, approved on the server. No tokens to copy.
- Acceleration added to a provider later (GPU, NPU) works on a worker as is, because a worker runs the same provider code.
- No cloud service and no sharing of results between users in this work.

## 4. Technical design

### 4.1 Analysis audio

Smart Fades and Sonic Analysis both start by turning the PCM of the stream into mono float audio, each with its own code. That step moves to the core, as one format for every provider.

- The analysis audio is mono, 32-bit float, at the sample rate of the stream, halved while that is above 48,000 Hz (88,200 becomes 44,100, 192,000 becomes 48,000). A source below 44,100 Hz is not upsampled.
- One format and no rate per provider, so sample rate conversion does not spread: the core converts once, and a provider only resamples to what its own models need (Smart Fades 22,050 and 16,000 Hz; Sonic Analysis 22,050 Hz for its features, while its CLAP model reads 44,100 Hz).
- Halving keeps every 1-second chunk exactly 1 second, and a source up to 48,000 Hz is not resampled in the core at all, so its results are exactly the same as before. Results of sources above 48,000 Hz move within rounding. No `analysis_version` bump; the pull request shows a comparison on real tracks before and after.
- `AudioAnalysisProvider` gets a yes/no attribute. A provider that sets it receives the analysis audio instead of the PCM of the stream, and `_start_analysis` is handed the matching `AudioFormat`. Smart Fades and Sonic Analysis set it and drop their own decode and downmix.
- The conversion happens per session at the one place where the controller hands a chunk to a provider (the `provider.process_pcm_chunk` call in `controllers/streams/audio_analysis.py`), off the event loop.
- The hooks a provider implements keep their names and signatures. Providers outside this repository implement them too.
- Loudness and AcoustID do not set it and keep the original PCM.
- Why not one fixed rate of 22,050 Hz for everything: Smart Fades gives the same results on it, but the similarity model of Sonic Analysis reads up to 44,100 Hz. Measured on 2026-12-31 on a library of FLAC files, finding the same artist on another album drops from 0.30 to 0.20 (mean average precision) on 22,050 Hz audio, and the attribute values would need a new fit. A fixed 44,100 Hz would resample every 48,000 Hz source for no gain.

### 4.2 Worker or local

Only a provider that takes the analysis audio can use a worker. That is the whole rule: Loudness needs the full stereo signal for an exact measurement and is cheap, and AcoustID is mostly lookups at AcoustID and MusicBrainz plus library writes, which only the server can do.

- `AudioAnalysisProvider.start_analysis` keeps its checks (unloading, maximum duration, stored version). Then it asks the worker pool of the analysis controller for the connection of this track: the one another provider of the track already holds, or else a free one, when its worker offers this provider's `domain` at this `analysis_version`. With one, the session is remote. Without one it runs as today when the provider can analyse on this host, and otherwise it is declined.
- The providers of a track that run on a worker share one connection. The audio is converted and sent once, where a local session calls `process_pcm_chunk`, and the worker hands it to each of its providers. In `finalize` a provider awaits its own result from the worker in place of `_finalize`. Storing the result, recording a failure and `post_analysis` are the existing code. A provider that is cancelled, aborted or unloaded leaves the connection, which closes when no provider is left.
- A session never moves between a worker and local.
- A host that fails a provider's hardware check: with at least one paired worker the provider still loads, without local analysis. Sonic Analysis skips its check in `handle_async_init` and marks itself so. Smart Fades cannot import its provider module there, so `setup()` in `providers/smart_fades/__init__.py` returns the shared remote-only provider class of the core; its `analysis_version` and `max_analysis_duration` move to `constants.py` so they are readable without the model libraries. Without a paired worker the hardware error stays as it is today.
- The base class gets one public way to run a session and return the result without storing it. The worker uses it, so it calls no private hooks.

### 4.3 The link

- The worker opens a WebSocket to a route on the server's existing web port (8095). No user sign-in on that route: the first frames are a Noise handshake, and nothing else is accepted before it completes.
- Noise comes from `noiseprotocol`, already in the dependency tree through aiosendspin; it becomes a direct pin. Sendspin's own Noise layer is not reused: it is tied to Sendspin's messages and its pairing store.
- A paired worker connects with `Noise_NNpsk0_25519_ChaChaPoly_SHA256`. The pre-shared key is that worker's own 32-byte key, so the key never crosses the network, both ends prove they hold it, and every frame is encrypted on plain http too. The worker names its id in clear first so the server can pick the key.
- After the handshake every message is encrypted. A Noise message holds at most 65,535 bytes and one second of analysis audio is up to 192,000 bytes, so a chunk is split over several messages and joined again on the worker: a provider sees the same chunks as it would locally.
- One connection carries one track, for every provider the worker runs for it, and is used once:
  1. Worker: hello with the protocol number and, per provider it can run after its own hardware checks, the `analysis_version`.
  2. Server, when it has a track: start with the sample rate, the duration and, per provider that takes part, its domain and its settings that change the result (today one: `clap_sampling` of Sonic Analysis). No item id, name, music provider or address.
  3. Server: the audio, once for all providers, then end.
  4. Worker: per provider the result (`AudioAnalysisData.to_dict()`) or an error with reason and retry time. A provider that has all it needs may answer before the end. Close after the last answer.
- Closing the connection cancels its track. The worker keeps as many connections open as it analyses tracks in parallel; a second worker adds more.
- A worker is used for a provider only when its `analysis_version` equals the server's. Otherwise the settings line of that worker says to update it. An unknown protocol number is refused with a clear message.
- The server awaits every send and the worker reads the next message after the provider took the chunk, so a slow worker slows its own track only. A stuck one hits the existing `CHUNK_HANG_GUARD_SECONDS` and is dropped.
- A lost connection records no failure: the track is analysed on a later play or scan run. An error from the worker is recorded like a local `AudioAnalysisError`.

### 4.4 Pairing

- The pair request is a WebSocket with `Noise_NN_25519_ChaChaPoly_SHA256` (no key yet). The worker sends its name and a new random id.
- Both ends show the same 6-digit code, which the user compares. It is derived from the handshake hash and a random value of each end. The worker commits to its value before it sees the server's, so a machine between the two cannot try values until both codes match.
- The server keeps pending requests in memory: at most 3, each for 10 minutes. A fourth is refused, and so is a request for an id that is paired already. Its settings show each request with the name and code and an Approve and a Reject button.
- On Approve the server creates a random 32-byte key, stores `{id, name, key, paired_at}` in the core config of the streams controller (the key as a secure value) and sends the key and its own server id over the open connection. The worker stores them with the server address.
- Removing a worker in the server's settings deletes its key. A worker whose key is refused drops its pairing and shows the pairing page again.
- This is new stored data under a new key, so there is nothing to migrate.

### 4.5 Worker mode

- `python -m music_assistant --analysis-worker`, also as `MASS_ANALYSIS_WORKER` in the environment (the pattern of `--safe-mode`). In Docker: the same image, that one variable, a data volume (models of about 700 MB and the pairing) and one published port for the page.
- It has its own short start path in `mass.py`, not flags threaded through `start()`: config, cache, the analysis runtime of the streams controller (executor, limits; no stream server, no database), every analysis provider that takes the analysis audio, loaded through its normal `setup()` and `handle_async_init()` with default settings and its hardware checks, then the page and the connection loop.
- The page is one static HTML file served by aiohttp. Unpaired: the servers found by browsing `_mass._tcp.local.` (the server announces that already), an address field, and after a request the code plus where to approve it. Paired: the server's name, whether it is connected and how many tracks it analysed.
- If the server's address changes, the worker finds it again by its id over mDNS when it can; otherwise the address is corrected on the page.
- Audio stays in memory. A worker has no library, no players, no API and announces nothing.

### 4.6 Server settings

In the core settings of the streams controller, category `audio_analysis`: a line per pending pair request (name, code, Approve, Reject) and a line per paired worker (name, state, Remove). The state is one of connected, analysing, not connected, or update the worker. To verify in the pull request: that lines and buttons which appear and disappear work in the core settings form with the existing entry types, without a change in the app.

### 4.7 Library scan

The nightly scan runs the same sessions, so it uses a worker without a change. After the measurement of section 6 the scan follows the worker's speed when every provider of a track runs on a worker, and starts when a worker connects (a desktop worker is off at night). How the scan paces itself on the server is separate work.

## 5. What leaves the server

The usage policy says audio flows to the user's speakers and stops there. A worker is the user's own second Music Assistant, and these guards keep it that way:

- Only analysis audio leaves the server: mono, never above 48,000 Hz. Never the stereo or surround stream a player gets.
- Only for what plays, and for the user's own files during a scan. The server pushes; a worker cannot ask for anything.
- No name, artist, id, provider or address of a track.
- A worker keeps audio in memory only and never writes it.
- Only a paired worker gets audio, over an encrypted link.

They are written into the usage policy, the README of the streams controller, the user docs and the list of policy guards in `CLAUDE.md`. The feed cannot be slowed to playback speed: the analysis of the next track has to finish in the minute before the mix (`NEXT_ITEM_LEAD_SECONDS`).

## 6. Pull requests

1. **Analysis audio in the core** (4.1). No change for the user.
2. **Worker link on the server**: the route, Noise, pairing and its settings, the worker pool, worker or local in the base class, the remote-only provider. Tested against a scripted worker.
3. **Worker mode**: the flag, the start path, the page, discovery, the connection loop, running a session without storing. README of the streams controller.
4. **Measure on real hardware**, then the scan at the worker's speed (4.7). An N100-class server with a Mac as worker: time to a result against local, memory and CPU of the server, tracks per hour in a scan.
5. **Docs and policy**: the docs page, one line in the usage policy, the guard line in `CLAUDE.md`.

Estimate: about 1,350 lines of code and 1,050 of tests over pull requests 1 to 3.

## 7. Tests

- Pull request 1: the providers' existing tests and the comparison of 4.1.
- The link, against an in-process server and a provider that needs no models: a full session, two providers on one connection with the audio sent once, a wrong key, another `analysis_version`, cancel, a lost connection, a stuck worker, a chunk split over several messages.
- Pairing: the same code on both ends, approve, reject, expiry, the limit of pending requests, a removed worker.
- Fallback: no worker, a busy worker, a host that fails the hardware check with and without a paired worker.
- One test in CI boots worker mode against an in-process server, so a change in the startup code cannot break it unnoticed.

## 8. Not built

- A cloud or paid service, and sharing results between users.
- Loudness and AcoustID on a worker.
- A pairing token, or a worker that announces itself.
- Compression for slow links: the link is meant for the home network.
- Text search of Sonic Similarity on a worker. It would be one more message on the same link (text in, vector out; the index stays on the server) and is a later step.
