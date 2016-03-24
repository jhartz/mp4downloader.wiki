MP4 Downloader stores info and code for individual video sites in a Video Site Module. These modules are located in `chrome/content/modules/sites/` in the MP4 Downloader codebase. For more on JavaScript Code Modules in Firefox extensions, see [JavaScript Code Modules](https://developer.mozilla.org/en-US/docs/Mozilla/JavaScript_code_modules/Using) on MDN.

## Examples

In order to understand a Video Site Module, examples may be the best teacher. Feel free to browse all the existing Video Site Modules in the [chrome/content/modules/sites/ directory](https://github.com/jhartz/mp4downloader/tree/master/chrome/content/modules/sites) in the MP4 Downloader source code.

## EXPORTED_SYMBOLS

Each video site module should export an object with the same name as the file (without the `.jsm`). This name should be a lowercase, alphanumerical representation of the site name. Example:

    var EXPORTED_SYMBOLS = ["youtube"];

## Exported Functions

The object exported above via `EXPORTED_SYMBOLS` should define the functions in this table. Each returns a JavaScript [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise). (When it says "return" in the description, assume this means "resolve the Promise with".)

If an error occurs during operation, the Promise should be rejected. The `reason` should be the return value of calling `createSiteError` from `chrome/content/modules/utils.jsm`.

function | description
---------|------------
`testWindow(contentWindow, downloadButtonCallback)` | Detect if the webpage represented by contentWindow is a video page for this site. If so, return an array of possible video formats detected (see *Video Formats Array* below), and, if `downloadButtonCallback` is not null, embed a Download button in the page that, when clicked, calls downloadButtonCallback. If the webpage is not a video page, return `false` (but still return successfully).
`getFormatsById(videoID, referrer)` | Return an array of the possible formats that that video is in (see *Video Formats Array* below).
`getIdFromLink(url)` | Test if the link represented by `url` is a valid link to a video page. If so, return the video ID. If not, return `false` (but still return successfully).
`downloadVideoByWindow(contentWindow, quality)` | Return params for saveVideo (see *Params for saveVideo* below) if contentWindow represents a video page (otherwise error).
`downloadVideoById(videoID, referrer, quality)` | Return params for saveVideo (see *Params for saveVideo* below) if successful (otherwise error).
`detectEmbeddedVideos(contentWindow)` | Detect and put a button below any embedded videos inside the page, using functions from `chrome/content/modules/embeds.jsm`. Return `true` if there are any embedded videos on the page or `false` if there aren't (but still return successfully).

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