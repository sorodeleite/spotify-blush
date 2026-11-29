# Development workflow

## Principles

1. Keep the visual palette independent from Spotify-specific implementation details.
2. Treat each Spotify app build as a separate compatibility target.
3. Do not infer compatibility from a version number alone.
4. Unknown builds stay unsupported until a repeatable test confirms behavior.
5. Prefer graceful disablement over a crash or a broken app.

## Before adding a supported build

Record all of the following:

- Spotify version name and version code, when available
- Android API level
- Device ABI (for example, arm64-v8a)
- Patch/tool version and source
- Screens or test notes for home, search, library, playlist and player
- Known regressions and rollback instructions

## Test checklist

- [ ] App launches without crashing
- [ ] Home screen renders
- [ ] Search works
- [ ] Library and playlists render
- [ ] Album and artist pages render
- [ ] Playback controls work
- [ ] Queue and now-playing screen work
- [ ] Navigation survives process restart
- [ ] No account credentials or session data are collected
- [ ] Rollback to the official app is documented

A build must not be added to `compatibility/versions.json` until the checklist has been completed on a real device.
