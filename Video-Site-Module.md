MP4 Downloader stores info and code for individual video sites in a Video Site Module. These modules are located in `modules/sites/` in the MP4 Downloader codebase. For more on JavaScript Code Modules in Firefox extensions, see [JavaScript Code Modules](https://developer.mozilla.org/en-US/docs/Mozilla/JavaScript_code_modules/Using) on MDN.

## Examples

In order to understand a Video Site Module, examples may be the best teacher. Feel free to browse all the existing Video Site Modules in the [modules/sites/ directory](https://github.com/jhartz/mp4downloader/tree/master/modules/sites) in the MP4 Downloader source code.

## EXPORTED_SYMBOLS

Each video site module should export an object with the same name as the file (without the `.jsm`). This name should be a lowercase, alphanumerical representation of the site name. Example:

    var EXPORTED_SYMBOLS = ["youtube"];

## Exported Functions

The object exported above via `EXPORTED_SYMBOLS` should define the functions in this table. Each receives two arguments: the first is an array of other arguments to the function and the second is a callback function. When a function description says "return", it means to call the callback function with the first argument (the `success` argument) set to `true` and the returned data as the second argument (see *Callback Functions* below).

function | description
---------|------------
`getFormatsByWindow([contentWindow], callback)` | Detect if the webpage represented by contentWindow is a video page. If so, return an array of possible video formats detected (see *Video Formats Array* below). If not, return `false` (but still return successfully).
`getFormatsById([videoID, referrer], callback)` | Return an array of the possible formats that that video is in (see *Video Formats Array* below).
`getIdFromLink([url], callback)` | Test if the link represented by `url` is a valid link to a video page. If so, return the video ID. If not, return `false` (but still return successfully).
`downloadVideoByWindow([contentWindow, quality], callback)` | Return params for saveVideo (see *Params for saveVideo* below) if contentWindow represents a video page (otherwise error).
`downloadVideoById([videoID, referrer, quality], callback)` | Return params for saveVideo (see *Params for saveVideo* below) if successful (otherwise error).
`detectEmbeddedVideos([contentWindow], callback)` | Detect and but a button below any embedded videos inside the page, using functions from `embeds.jsm`. Return `true` if there are any embedded videos on the page or `false` if there aren't (but still return successfully).

### Callback Functions

All the API functions defined above have a callback function. This will be called with two arguments: the first will be the status (`true` for success, `false` for error), and the second will be either an error array (if the first is `false`) or any data result (if the first is `true`).

### Error Array

An Error Array is an array of strings that define an error (commonly abbreviated `errarr` in the source code... "ERRor ARRay"). The first string in the array is an error message that can be presented to the user (be sure to use localizations), and the second is extra error data in case an error report is submitted (doesn't need to be localized, or even understandable by the user).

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

The *params for saveVideo* is an object with any or all of the following options:

key | value
----|------
url | The URL of the actual MP4 video file
referrer | The URL of the video page
title | The title of the video
author | The author of the video
site | The site from which the video was downloaded (should always be the same inside the module)
quality | The quality that the video was downloaded in (either 0 or 1; see *Quality Value* above).

## Loading the Module

For each module, add an entry to the `SITE_MODULES` array in `util.jsm` (this entry should be the same as the file name (without the `.jsm`) and the entry in the `EXPORTED_SYMBOLS` array).