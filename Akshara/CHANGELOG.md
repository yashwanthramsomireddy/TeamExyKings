# Changelog

## 1.1.0 - 2027-01-01

### New: Rhymes
- A sixth module. Twenty-one short rhymes, three in each of the seven languages.
- Every rhyme was written for Akshara. None is a traditional or published rhyme, so there is
  nothing to licence and nothing that can be taken down.
- Tap any line to hear it on its own, or "Read it all" to hear the whole rhyme.
- A plain English meaning under each line, so a parent who does not read the script can
  follow along. Toggle it from the top bar.

### Three more scripts
- Kannada vowels and consonants (swaragalu, vyanjanagalu).
- Gujarati vowels and consonants (swar, vyanjan).
- Malayalam vowels and consonants (swarangal, vyanjanangal).
- Fifteen tracing sets in all, across English, Tamil, Telugu, Hindi, Kannada, Gujarati and
  Malayalam, with a language filter on the set list.

### Tracing
- A Next button sits beside Check. Next scores the attempt first, so the stars earned always
  appear before the letter changes.
- A letter is read aloud the moment the trace passes, tying the shape to the sound.

### Animals
- Grown from 25 to 55, grouped into home and farm, wild, birds, in the water, and small
  creatures.
- Every animal is now named in all seven languages.

### Look and feel
- Animated splash screen: the A draws itself stroke by stroke, then the star spins into place.
  The home screen settles in behind it rather than snapping on.
- Every popup in the app is pitch black with a white outline, matching the theme. On the White
  theme they flip to white with a dark outline so that theme stays readable.

### Behaviour
- From the Exit popup, pressing Back a second time closes the app.
- "More TeamExyKings apps" opens straight away with no parental question. The support email,
  the website, the legal pages, Rate us and the Play update flow are all still gated.

### Build
- Release signing reads `AKSHARA_UPLOAD_STORE_FILE`, `AKSHARA_UPLOAD_STORE_PASSWORD`,
  `AKSHARA_UPLOAD_KEY_ALIAS` and `AKSHARA_UPLOAD_KEY_PASSWORD`. If any is blank, or the
  keystore is not at that path, the release build stays unsigned instead of failing.
