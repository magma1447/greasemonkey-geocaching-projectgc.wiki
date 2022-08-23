## Description
**Last Log was a DNF** is a feature that displays blue text just below the difficulty/terrain sections of a geocache page.  It will display the following blue colored text: "Cache Issues: The latest log for this cache is a DNF, please read the log before before beginning your search." (see below).

<img src="https://github.com/jewettg/jewettg/blob/main/geocaching/latest_log_dnf.png" width="500">


## Change Log
<table width="100%" cellpadding="4" cellspacing="0">
<tr>
<td width="30%">2022-08-23</td>
<td width="70%">Updated the code to account for the changes in the HTML. A span was added. Around Line 855, changed from:<br>
<pre>
// If the first log is a DNF, display a blue warning on top of the page
     if($('#cache_logs_table tr:first td div.LogDisplayRight strong img').attr('src') === '/images/logtypes/3.png') {</pre>--> to:
<pre>
// If the first log is a DNF, display a blue warning on top of the page
     if($('#cache_logs_table span.h4 img').attr('src') === '/images/logtypes/3.png') {
</pre></td>
<tr>
</table>