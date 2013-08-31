This page contains some standard test utilities that can be helpful when testing a new MP4 Downloader release.

### Embedded Videos

- Some examples of embedded videos from various supported sites: http://jhartz.github.com/mp4downloader/embed-examples.html
- http://android-developers.blogspot.com/2011/07/new-android-market-for-phones.html - YouTube video embedded via iframe
- http://news.cnet.com/8301-13579_3-20097156-37/the-charisma-of-steve-jobs-video-roundup/ - Tons of YouTube videos embedded via iframes

### Individual Videos

- http://www.youtube.com/watch?v=7vMUvgce_5s - Hitler rants about all the Hitler rants
- http://www.youtube.com/watch?v=JL6Wasm2J-8 - Has a forward slash in the filename (fun to test `saveVideo()`)
- http://www.youtube.com/watch?v=BaW_jenozKc - Lots of weird characters in filename
- Others at https://github.com/rg3/youtube-dl/blob/master/youtube_dl/extractor/youtube.py#L307 ("_TESTS")

Error message tests:

- http://www.youtube.com/watch?v=1UR6klggoJo&feature=player_embedded - video blocked due to copyright issues in the US
- http://www.youtube.com/watch?v=F4P3j8dh2ro - unavailable video
- http://www.youtube.com/watch?v=6TT19cB0NTM - blocked due to copyright
- http://www.youtube.com/watch?v=rGKfrgqWcv0 - embedding restricted
- http://www.youtube.com/watch?v=1SWoFsSYERI - embedding disabled