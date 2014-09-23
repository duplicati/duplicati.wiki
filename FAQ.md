# Duplicati FAQ
## This page contains frequently asked questions, and serves as a place to contain those answers

**Q**: <a name="verification-bug"></a>I get a message like: `remote file duplicati-abcdef.dindex.zip.aes is listed as Verified with size 200000 but should be -1, please verify the sha256 hash ""`. What does it mean?

**A**: Duplicati version 2.0 keeps track of the state of remote files.
Due to a bug this was not correctly handled until version 2.0.0.65. To remedy this, a check was added to 2.0.0.65 that discovers when the remote file was not registered correctly.

Running the "repair" or "verify" command should fix the issue.

***

**Q**: <a name="windows-sandboxing"></a>I get an error message about sandboxing, and Duplicati will not run?

**A**: This is caused by unpacking a zip file.
This problem will be resolved once Duplicati has MSI installers.

To resolve it, delete the folder where you unpacked Duplicati, then remove the "Blocked" attribute from the zip file. To do this, right click the zip, choose "Properties" and then click the Unblock button. Now you can extract the files from the zip archive without issues.

The error message reads something like:
"An attempt was made to load an assembly from a network location which would have"
" caused the assembly to be sandboxed in previous versions of the .NET Framework."

A thread discussing the Windows "feature" can be found here:
https://superuser.com/questions/38476/this-file-came-from-another-computer-how-can-i-unblock-all-the-files-in-a

***

**Q**: <a name="skydrive-1.3"></a>SkyDrive / OneDrive does not work?

**A**: Microsoft changed something in their service after the change to the name OneDrive.
This change broke support for OneDrive in Duplicati, but has been fixed in Duplicati 2.0.
No fix is available for 1.3.x, you can use a workaround where you mount OneDrive as a WebDAV folder:
http://blog.lazut.in/2012/12/skydrive-webdav-access.html

***

**Q**: <a name="1.3-status"></a>Is 1.3.x dead?

**A**: Yes. We do not have the man-power to maintain 1.3.x and develop 2.0.
You can continue to use it, but we do not develop on it ourselves, as we have chosen to focus on 2.0.
Feel free to checkout the 1.3.x branch if you want to continue the development of that version.

***

**Q**: <a name="how-to-translate"></a>Can I please translate the user interface to my favorite language?

**A**: Not yet. We are not at a place where the UI is stable enough to translate.
We do not have a format or a method for applying the translations.


***
