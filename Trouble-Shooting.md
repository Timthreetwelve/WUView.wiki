### If you have reason to suspect that WUView isn't returning correct information, try the following:

- Read the [known issues](https://github.com/Timthreetwelve/WUView/wiki/Known-Issues) page.

- Check the Excluded items `Settings -> Edit Exclude List` to make sure that what you're expecting to see isn't being excluded.

- Execute the PowerShell script found [here](https://gist.github.com/Timthreetwelve/838c624fe1f4bdedfea56667778c8e97). The script will display the total number of updates and list all updates by date and the update title.

- If you need to open a [bug report](https://github.com/Timthreetwelve/WUView/issues/new/choose), please ensure that the log includes debug messages `Settings -> Application Settings -> ✅ Include debug level messages in log file` and the attach the log file (found in the  *%Temp%\T_K*  folder) to the issue.