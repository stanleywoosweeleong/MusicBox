# 旧时光八音盒 · Vintage Music Box · Kotak Muzik Klasik

https://stanleywoosweeleong.github.io/MusicBox/

A 3D wind-up music box with dancing porcelain figures, painted scenes and a calendar of festivals. In Chinese, English and Malay. Free, and works offline.

- **Publishing a change:** push to `main`. There is no version number to bump. Open apps show "A new version is ready" after `index.html` changes.
- **Desktop view:** from 1000 px wide, or a phone lying on its side. Otherwise the mobile view. The app picks it by itself.
- **Adding a tune:** add an entry to `TUNES` in `index.html`. `m` is the melody as `note:length` (`R` is a rest), `h` is one chord per `span`, `u` is the seconds per unit. Only add melodies that are out of copyright.
- **Music boxes:** `BOXES` lists them and `KIT` builds each one (classic, grand stage, carousel, snow globe, jewelled egg, swan lake, pet party, Swiss chalet, Dutch windmill, nesting dolls, palace lantern, Nativity, giant durian). Parts that never move are merged by `fuse`; list the moving ones in the box's `move`. `bx` in the calendar says which one goes with each festival.
- **Adding a festival:** add an entry to `EVENTS`. Chinese New Year dates are in a table up to 2036; the other moving feasts are worked out each year.
- **Sound** is made in the app, tooth by tooth. There are no recordings.

Libraries and fonts: three.js r160 (MIT), with its one-line "deprecated" console notice taken out; Elsie Swash Caps, Alegreya Sans and ZCOOL XiaoWei (SIL Open Font License 1.1; XiaoWei is cut down to the characters used).
