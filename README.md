# Pranto TV Anime — TV Edition

The TV edition of Pranto TV Anime: Pranto TV's remote-first Android TV app
(final v2.1.21 feature set) carrying only the anime/cartoon channels, in the
orange + white theme.

- Package `com.ahad.prantotvanimetv`, label "Pranto TV Anime" — installs
  alongside Pranto TV and the phone Pranto TV Anime app.
- Channels live in `channels.m3u` at this repo's root; the app re-fetches it
  on every start (cache → built-in asset fallback), so channel fixes never
  need a new APK.
- Features: combined numbered list with favourites top block, in-list
  hold-OK action mode, digit jumps (fullscreen and in-list), search, hidden
  Settings (type 7612: remapping, reorder editors, backup/restore, playback
  log), self-healing playback (stall watchdog + recovery ladder).
