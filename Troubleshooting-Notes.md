### Share Counts Not Updating - Remaining at Zero Always
* Add ?sw_cache=rebuild to the end of the URL, then check the resulting page to see if any PHP errors are being output. This will show us if there is an error occurring when the plugin attempts to fetch updated count numbers in the background.

##### Possible Errors:
* Error: Call to undefined function curl_multi_init(): This error indicates the cURL is not enabled on the server's PHP configuration. This can usually be fixed by simply contacting the hosting provider and asking that it be enabled.
