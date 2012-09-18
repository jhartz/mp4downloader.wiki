This page contains some standard test utilities that can be helpful when testing a new MP4 Downloader release.

### Embedded Videos

- Some examples of embedded videos from various supported sites: http://jhartz.github.com/mp4downloader/embed-examples.html
- http://android-developers.blogspot.com/2011/07/new-android-market-for-phones.html - YouTube video embedded via iframe
- http://news.cnet.com/8301-13579_3-20097156-37/the-charisma-of-steve-jobs-video-roundup/ - Tons of YouTube videos embedded via iframes
- http://www.avforums.com/forums/view_introduction.htm - YouTube video with autoplay and HD by default embedded via object (although Firefox just uses the embed)
- http://www.google.com/support/youtube/bin/answer.py?hl=en&answer=57788 - Embedded YouTube videos with embed URLs that are relative to the current protocol (ie. `//www.youtube.com/...`)
- http://info.scratch.mit.edu/About_Scratch - Embedded Vimeo videos; one of which doesn't have a MP4 version

### Individual Videos

- http://www.youtube.com/watch?v=1UR6klggoJo&feature=player_embedded - Video blocked due to copyright issues in the US (just to test error message)
- http://www.youtube.com/watch?v=F4P3j8dh2ro - Video blocked in the US (just to test error message)
- http://www.youtube.com/watch?v=7vMUvgce_5s - Hitler rants about all the Hitler rants
- http://www.youtube.com/watch?v=6TT19cB0NTM - Embedding is disabled on this video (so we can't use get_video_info)
- http://www.youtube.com/watch?v=JL6Wasm2J-8 - Has a forward slash in the filename (fun to test `saveVideo()`)