# riig3n_sounds

RiiG3N's own sounds (the "Deep Velvet" set). Resources only, nothing else.

| Sound | Android | iPhone | Flutter asset |
|---|---|---|---|
| Ringing tone (someone calls me) | `@raw/riig3n_ringing` | `riig3n_ringing.caf` | `assets/audios/riig3n_ringing.wav` |
| Message tone | `@raw/riig3n_message` | `riig3n_message.caf` | `assets/audios/riig3n_message.wav` (Android, app open) |
| Ringback (the other phone rings) | - | - | `assets/audios/riig3n_ringback.wav` |
| Call ended (the other person hung up) | - | - | `assets/audios/riig3n_call_ended.wav` |
| Busy (they declined, or are on another call) | - | - | `assets/audios/riig3n_busy.wav` |

- Android: `android/src/main/res/raw` is merged into the app's resources. The
  Android plugin class does nothing; it only exists so Flutter includes this
  library (and its resources). `res/raw/riig3n_sounds_keep.xml` stops release shrinking from
  removing the two sounds.
- iPhone: `ios/Sounds/*.caf` are added to the app's Runner target (main app
  bundle) by the app's Podfile `post_install`. This package has no iOS plugin.
- Flutter: `AudioSource.asset('assets/audios/riig3n_ringback.wav',
  package: 'riig3n_sounds')`.

The files are level-matched and the ringing tone and ringback loop seamlessly:
do not re-encode, trim or normalise them.
