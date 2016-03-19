## Welcome to the gvpngate wiki!



To do list
==========

03/19/2016
 - Find a way to determine the system connection folder. Currently it's hardcoded as "/etc/NetworkManager/system-connections/" and that may be different on other distros and/or versions. Perhaps via a preferences dialog box.

- Add a Preferences Dialog and accompanying ini file.

- Change use of system() calls to fork()/exec() calls for security.

- Rewriter gvpngate_suid to be more safe security-wise.

- Add some "real" error-handling to replace "This sucks!" messages.

 