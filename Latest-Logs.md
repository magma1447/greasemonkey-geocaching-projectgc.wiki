## Description
**Latest Logs** is a feature that displays the a graphical summary of the 5 most recent logs of a geocache.  It will display the icons that represent the kinds of logs) at the top of the page under the section for the size of the Geocache (see below).

<img src="https://github.com/jewettg/jewettg/blob/main/geocaching/latest_logs.png" width="500">


## Change Log
<table width="100%" cellpadding="4" cellspacing="0">
<tr>
<td width="30%">2022-08-23</td>
<td width="70%">Updated the code to account for the changes in the HTML. A span was added. Around Line 1082, changed from:<br>
<pre>
if (latestLogs.length < 5) {
    var node = $(jNode).find('div.HalfLeft.LogType h4 img[src]'),
        logType = {};</pre>--> to:
<pre>
if (latestLogs.length < 5) {
    var node = $(jNode).find('span.h4 img[src]'),
        logType = {};</pre></td>
<tr>
</table>