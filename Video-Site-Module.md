MP4 Downloader stores info and code for individual video sites in a Video Site Module. These modules are located in `modules/sites/` in the MP4 Downloader codebase. For more on JavaScript Code Modules in Firefox extensions, see [JavaScript Code Modules](https://developer.mozilla.org/en-US/docs/Mozilla/JavaScript_code_modules/Using) on MDN.

## EXPORTED_SYMBOLS

Each video site module should export an object with the same name as the file (without the `.jsm`). This name should be a lowercase, alphanumerical representation of the site name. Example:

    var EXPORTED_SYMBOLS = ["youtube"];

## Exported Functions

The object exported above via `EXPORTED_SYMBOLS` should define the functions in this table. Each receives two arguments: the first is an array of other arguments to the function and the second is a callback function that should be called with one argument (the return value).

function | description
---------|------------
`getFormatsByWindow([contentWindow], callback)` | Detect if the webpage represented by contentWindow is a video page. If so, return an array of possible video formats detected (see below). If not, return `false`.
`getFormatsById([video id, referrer], callback)` | Return an array of the possible formats that that video is in (see below), or `false` on failure.
`getIdFromLink([url], callback)` | Test if the link represented by `url` is a valid link to a video page. If so, return the video ID. If not, return `false`.
`downloadVideoByWindow([contentWindow, quality], callback)` | Return a download result array (see below).
`downloadVideoById([video id, referrer, quality], callback)` | Return a download result array (see below).
`detectEmbeddedVideos([contentWindow], quality)` | Detect and but a button below any embedded videos inside the page, using functions from `embeds.jsm`. Return `true` if there are any embedded videos on the page or `false` if there aren't.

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
any string | site-specific (from `getVideoFormats(...)` or `detectVideos(...)`)

### Download Result Array

This is an array with two values:

- success (true/false)
- if successful, *params for saveVideo*; if unsuccessful, error message

The *params for saveVideo* is an object with any or all of the following options:

key | value
----|------
url | The URL of the actual MP4 video file
referrer | The URL of the video page
title | The title of the video
author | The author of the video
site | The site from which the video was downloaded (should always be the same inside the module)
quality | The quality that the video was downloaded in (either 0 or 1; see [Quality Value](Video-Site-Module#quality-value))

## Loading the Module

For each module, add an entry to the `SITE_MODULES` array in `util.jsm` (this entry should be the same as the file name (without the `.jsm`) and the EXPORTED_SYMBOLS object).