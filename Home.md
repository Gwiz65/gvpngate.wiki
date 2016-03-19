## Welcome to the gvpngate wiki!



To do list
==========

03/19/2016
 - Find a way to determine the system connection folder. Currently it's hardcoded as "/etc/NetworkManager/system-connections/" and that may be different on other distros and/or versions. Perhaps via a preferences dialog box.

- Add a Preferences Dialog and accompanying ini file.

- Preference setting for custom DNS, for example, Google's (8.8.8.8;8.8.4.4). Currently it is set to Auto when connection is created. This can be set in Network Manager after connection is created, but it would be nice to have set before the connection ever attempts to connect.

- Change use of system() calls to fork()/exec() calls for security.

- Rewrite gvpngate_suid to be more safe security-wise.

- Add some "real" error-handling to replace "This sucks!" messages.

 