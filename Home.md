###**Welcome to the Gvpngate wiki!**


![](https://github.com/Gwiz65/gvpngate/blob/master/gvpngate.png)

Gvpngate is a VPN Gate frontend for Gnome Network Manager.  Gvpngate will will create OpenVPN connection entries based on the vpn list provided by the VPN Gate project.  For more information concerning the VPN Gate project please visit http://www.vpngate.net.  Valid connections will remain in Gnome Network Manager, even after Gvpngate is closed.  To remove connections created by Gvpngate, use Gnome's Network Settings dialog.  Gvpngate is not required to be running to use the created connections.

### [Main Project Website](http://gwiz65.github.io/gvpngate/)

***
_**News**_

03/22/2016
- [Version 0.45](http://github.com/Gwiz65/gvpngate/releases/tag/v0.45) released. Fixed configure error. (Note to self: don't edit files with a Windows editor)

03/22/2016
- [Version 0.44](http://github.com/Gwiz65/gvpngate/releases/tag/v0.44) released.

03/20/2016
- [Version 0.43](http://github.com/Gwiz65/gvpngate/releases/tag/v0.43) released.

***

_**To do list**_

03/19/2016
 - Find a way to determine the system connection folder. Currently it's hardcoded as "/etc/NetworkManager/system-connections/" and that may be different on other distros and/or versions. Perhaps via a preferences dialog box.

- Add a Preferences Dialog and accompanying ini file.

- Preference setting for custom DNS, for example, Google's (8.8.8.8;8.8.4.4). Currently it is set to Auto when connection is created. This can be set in Network Manager after connection is created, but it would be nice to have set before the connection ever attempts to connect.

- Change use of system() calls to fork()/exec() calls for security.

- Rewrite gvpngate_suid to be more safe security-wise.

- Add some "real" error-handling to replace "This sucks!" messages.

 