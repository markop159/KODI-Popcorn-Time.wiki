1. Bugs [Milestone: Version 0.7.0](https://github.com/Diblo/KODI-Popcorn-Time/milestones/Version%200.7.0)
2. Write TV-shows provider with metadata and subtitle provider.
   - TV source and how
      - https://git.popcorntime.io/popcorntime/eztv-api
      - https://github.com/popcorn-official/popcorn-api
      - https://github.com/maxkueng/eztvapi
   - Default meta provider http://TheTVDB.com/
   - http://www.opensubtitles.org/ - A subtitle provider that can gantere the subtitles suit, are welcome.
      - Or maby http://sub.torrentsapi.com/list?imdb=tt0371746 used by https://popcorn-time.se (Found in Android source. `\base\src\main\java\se\popcorn_time\base\providers\subtitles`)
3. Check available space on android device
    - [Issue 68](https://github.com/Diblo/KODI-Popcorn-Time/issues/68)
    - stackoverflow.com [replacement for python statvfs](http://stackoverflow.com/questions/1749928/replacement-for-python-statvfs#comment42443537_1749950)
    - developer.android.com [StatFs](http://developer.android.com/reference/android/os/StatFs.html)
    - groups.google.com [os.statvfs](https://groups.google.com/forum/#!msg/python-for-android/v9rb5d3l7Ok/IyQBFEV6FqsJ)
    - Maby a solution to this http://stackoverflow.com/questions/4260116/find-size-and-free-space-of-the-filesystem-containing-a-given-file
4. torrent2http is not compatible with PIE.
   - https://en.m.wikipedia.org/wiki/Position-independent_code
   - http://stackoverflow.com/questions/24818902/running-a-native-library-on-android-l-error-only-position-independent-executab
   - https://golang.org/src/cmd/go/build.go?h=pie
5. Fix overlay text in player
6. Other [Milestone: Version 0.7.0](https://github.com/Diblo/KODI-Popcorn-Time/milestones/Version%200.7.0)