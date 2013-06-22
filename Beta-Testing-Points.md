If you have time, it would really help us if you could test [MP4 Downloader beta versions](http://jhartz.github.com/mp4downloader/beta.html). In addition to general video downloading, here are some points that must be tested extremely well before the release:

- New options dialog
  - **New default download folder option**
  - Revamped default filename options
  - Revamped DownThemAll options (super-test each possible DownThemAll configuration)
- **SeaMonkey support**
- Dailymotion support
- Vimeo CouchMode support
- Flashblock compatibility
- HTTPS Everywhere compatibility
- Embeds in web pages
- YouTube's Feather interface
- HTML5 players from YouTube, Dailymotion, and Vimeo
- New default toolbar button location
- Facebook Video support
- When an embedded video was inserted onto a page after the page loaded, it won't get the "Download Video as MP4" button below it. When you hit the toolbar button on a page that isn't a video page, it should check to see if any new embedded videos have shown up in the page. (This needs to be tested. The easiest way to test this is to post a link to a video on one of the supported sites to your Facebook wall. Facebook doesn't show the actual embed right away - it shows a little thumbnail of the video with a play button on it, and when you click the thumbnail the actual embed appears. A click of the toolbar button should be enough for MP4 Downloader to recognize the embed and put the "Download Video as MP4" button below it.)

If you have *any* feedback, please [contact us](http://jhartz.github.io/mp4downloader/contact.html). Please mention that you are testing a beta version, and include anything that went wrong or any suggestions you have (with plenty of details).

Some more internal things for developers to test:
- Pref migration (1.3.0 -> 1.3.3, 1.3.2 -> 1.3.3)
- `#!` URLs for FB vids (including on video.php, photo.php, and URLs that look like they're going to one of those but actually aren't); and test each occurrence in code
- HTML5 players, *AND* HTML5 embeds? (on ALL supported sites)
- All changes from `var` to `let` and check where we should change more (like in `mp4download()` and all for loops, like in `getEmbeddedVideos()`)
    - Test the `let`s in AJAX funcs, etc., plus a general search throughout the codebase for other places where they might exist
- Test 1080p videos from Dailymotion (well, everything from Dailymotion)