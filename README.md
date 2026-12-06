# Windows-10-accessories-on-Windows-11
Starting with Windows 11 build 21354, all the system-included accessories were migrated to UWP. The UWP versions feel bloated and awkward to use. For this reason, I have replaced all the built-in accessories with their Windows 10-style counterparts.

Why do this? The Windows 11 Enterprise LTSC, Windows 11 IoT Enterprise LTSC, and the corresponding Windows Server editions come with these components preinstalled, so restoring the Windows 10 accessories is unnecessary on those builds. On all other editions, you will need to uninstall Paint, Notepad, and Snipping Tool before proceeding.

# How to use?

Go to the Releases page and download the file: functions.zip.

Extract it, then copy the files to your Windows 11 virtual machine. If your current OS is Windows 11, you may use it directly. Be sure to read the instructions on the Releases page carefully. Uninstall the UWP versions of Paint, Notepad and Snipping Tool.

Double-click Install.bat, enter the corresponding language code when prompted. After that, open All apps in the Start menu. You will see Paint, Calculator, Notepad and Snipping Tool. Launch them — they should feel just like the ones included with Windows 11 Enterprise LTSC and IoT Enterprise LTSC.
