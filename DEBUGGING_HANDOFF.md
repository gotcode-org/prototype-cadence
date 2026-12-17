# Discord music bot debugging handoff

## Current checkout

- Repository: `gotcode-org/prototype-cadence`
- Diagnostic branch: `debug/youtube-audio-diagnostics`
- Code under investigation: `src/player.py`
- Diagnostics were added only on this branch. Keep `main` unchanged.

## Symptoms

YouTube and Pandora playback both appear active in Discord, but no one hears audio. Recreating the cache directory did not help.

## Evidence collected

- The YouTube path read a full track of 53,489,952 PCM bytes. FFmpeg exited with status 0, the playback callback received no error, and cache cleanup completed.
- PCM level readings throughout playback were nonzero, with peaks near full scale. Those readings are before the player's volume transform.
- Pandora playback was also silent. Its FFmpeg output included duplicate `-ac` and `-ar` option warnings; the final values were stereo and 48 kHz.
- Packet captures showed regular UDP audio-sized traffic leaving the Docker host and return traffic from the voice endpoint. This makes a basic UDP egress block unlikely, but does not prove Discord accepted or decoded the audio.
- Runtime versions reported by the bot: Python 3.11.18, discord.py 2.7.1, PyNaCl 1.5.0, davey 0.2.1.

## Strongest current lead

At join and at playback start, the voice state was:

```text
mode=aead_xchacha20_poly1305_rtpsize
dave_protocol_version=1
dave_session=True
can_encrypt=False
dave_downgraded=False
```

The monitor showed no state change during the full track. In discord.py 2.7.1, `can_encrypt` is true only when the DAVE protocol version is nonzero, a DAVE session exists, and that session is ready. Outgoing Opus audio is DAVE-encrypted only when `can_encrypt` is true. This points to a DAVE/MLS session that never becomes ready, but the root cause is not confirmed yet.

## Next diagnostic run

The latest branch adds narrowly filtered DAVE/MLS debug messages from discord.py, along with the playback encryption-state monitor.

1. In the existing checkout of `debug/youtube-audio-diagnostics`, run `git pull`.
2. Rebuild/restart the bot using the normal deployment process.
3. Join voice and play one track.
4. Review the DAVE/MLS handshake messages and the `Voice encryption during playback` lines. Identify which handshake event is missing or where the sequence stops.

Avoid package updates until these logs are reviewed. Do not include signed YouTube or Pandora media URLs in shared logs.
