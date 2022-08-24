## Description
**Log Links (All Logs, Yours, Friends, Gallery)** is a feature that enhances and adds additional links to the already existing "All Logs | Gallery" links just above the log list.  This feature, _when fully implemented_ will display the following (example):

> View all logs (49) | Yours (1) | Friends (20) | Gallery (42)

This feature is currently broken and does not function properly.  This is cited in Github Repo Issues: #115 and #116.

## Change Log

### 2022-08-24; Issue #112.  Fixed in v2.3.15
Updated the code to account for a typo in the code, adding an escaped single quote.  Around Line 1011, changed from:<br>
<pre>
// If the first log is a DNF, display a blue warning on top of the page
     if($('#cache_logs_table tr:first td div.LogDisplayRight strong img').attr('src') === '/images/logtypes/3.png') {</pre>--> to:
<pre>




</pre>