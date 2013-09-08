MP4 Downloader stores info and code for individual video sites in a Video Site Module. These modules are located in `modules/sites/` in the MP4 Downloader codebase. For more on JavaScript Code Modules in Firefox extensions, see [JavaScript Code Modules on MDN](https://developer.mozilla.org/en-US/docs/Mozilla/JavaScript_code_modules/Using).

## `EXPORTED_SYMBOLS`

Each video site module should export an object with the same name as the file (without the `.jsm`). This name should be a lowercase, alphanumerical representation of the site name. Example:

    var EXPORTED_SYMBOLS = ["youtube"];

## Exported Functions

The object exported above via `EXPORTED_SYMBOLS` should define these functions:

function                              | description
--------------------------------------|------------
`detectVideos(contentWindow)`         | return an array of possible video formats detected (in order of quality) or false
`detectEmbeddedVideos(contentWindow)` | true/false (indicating if there are any)... func to add btn below in util.jsm

- `isVideoLink(url)` - true/false
- `getVideoFormats(video id, referrer)` - array of possible video formats detected
- `downloadVideoByWindow(contentWindow, quality)` - params for saveVideo
- `downloadVideoByID(video id, referrer, quality)` - params for saveVideo
- `downloadVideoByLink(url, referrer, quality)` - params for saveVideo
