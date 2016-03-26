MP4 Downloader stores info and code for individual video sites in a Video Site Module. These modules are located in `chrome/content/modules/sites/` in the MP4 Downloader codebase. For more on JavaScript Code Modules in Firefox extensions, see [JavaScript Code Modules](https://developer.mozilla.org/en-US/docs/Mozilla/JavaScript_code_modules/Using) on MDN.

## Examples

In order to understand a Video Site Module, examples may be the best teacher. Feel free to browse all the existing Video Site Modules in the [chrome/content/modules/sites/ directory](https://github.com/jhartz/mp4downloader/tree/master/chrome/content/modules/sites) in the MP4 Downloader source code.

## EXPORTED_SYMBOLS

Each video site module should export an object with the same name as the file (without the `.jsm`). This name should be a lowercase, alphanumerical representation of the site name. Example:

    var EXPORTED_SYMBOLS = ["youtube"];

## Exported Functions

The object exported above via `EXPORTED_SYMBOLS` should define the functions in this table. Many will return a JavaScript [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise). (For these cases, when it says "return" in the description, assume this means "resolve the Promise with".)

If an error occurs during operation, either an exception should be thrown or the Promise should be rejected. The exception (or `reason` for the promise) should be the return value of calling `createSiteError` from `chrome/content/modules/utils.jsm`.

function | return type | description
---------|-------------|------------
`testWindow( contentWindow )` | `boolean` | Detect whether the webpage represented by contentWindow is a video page for this site. If so, return true; otherwise, return false.
`injectDownloadButton( contentWindow, callback )` | none | Embed a Download button in the webpage represented by contentWindow that, when clicked, calls `callback`. Use the "Download" and "Download Video as MP4" localized strings from `mp4downloader.properties`. (Assume that the page is a video page for this site, i.e. it has already been tested with `testWindow`.)
`getFormatsByWindow( contentWindow )` | `Promise.<Array>` | Return an array of the possible formats that the video is in (see *Video Formats Array* below). (Assume that the page is a video page for this site, i.e. it has already been tested with `testWindow`.)
`getFormatsById( videoID, referrer )` | `Promise.<Array>` | Return an array of the possible formats that that video is in (see *Video Formats Array* below).
`getIdFromLink( url )` | `string` | Test if the link represented by `url` is a valid link to a video page. If so, return the video ID. If not, return `null` (but still return successfully).
`downloadVideoByWindow( contentWindow, quality )` | `Promise.<Object>` | Return params for saveVideo (see *Params for saveVideo* below). (Assume that the page is a video page for this site, i.e. it has already been tested with `testWindow`.)
`downloadVideoById( videoID, referrer, quality )` | `Promise.<Object>` | Return params for saveVideo (see *Params for saveVideo* below) if successful (otherwise error).
`detectEmbeddedVideos( contentWindow )` | `boolean` | Detect and put a button below any embedded videos inside the page, using functions from `chrome/content/modules/embeds.jsm`. Return `true` if there are any embedded videos on the page or `false` if there aren't (but still return successfully).

### Video Formats Array

This is an array of objects, each representing a particular video quality. They should be in order from highest quality to lowest quality. Each object in the array should have these keys:

key | value
----|------
name | human-readable name (ie. 420p, 1080p, etc.)
quality | [quality value](Video-Site-Module#quality-value)

### Quality Value

parameter | value
----------|------
0 | normal quality
1 | highest quality
any string | site-specific (from `getFormatsBy..(...)` or `detectEmbeddedVideos(...)`)

### Params for saveVideo

The *params for saveVideo* is an object with the following properties:

key | value
----|------
url | The URL of the actual MP4 video file (required)
referrer | The URL of the video page
title | The title of the video
author | The author of the video
site | The site from which the video was downloaded (should always be the same inside the module)
quality | The quality that the video was downloaded in (either 0 or 1; see *Quality Value* above).

## Loading the Module

For each module, add an entry to the `sites` array in `chrome/content/modules/sites.jsm` (this entry should be the same as the file name (without the `.jsm`) and the entry in the `EXPORTED_SYMBOLS` array).