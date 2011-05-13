# Onion Terminal

oterm is a web browser unix terminal. It serves a console so you can access your server from anywhere in the world where you have an Internet connection. It effectively is an xterm in a browser.

Main features:

* **Standalone** Just the executable contains everything you need to serve the terminal.
* **Secure** It uses SSL to ensure you use a secure channel.
* **Authenticated** It uses PAM to check user authentication, so its easily extensible to use passwd, LDAP, htpasswd files...
* **Session management** It exports as many sessions as wanted, per user. So its also a screen replacement.
* [[AGPL license]].

As an example of what is possible, vi, vim, emacs, zile, htop, top... all work perfectly.

As its over HTTP, there is no connection session, so user can disconnect and come back whenever they feel is necessary, with no need to close the sessions.

Missing features:

* **Screen resizing** Help wanted here as I could not manage to make it work, and believe me I tried.
* **Some escape codes** There are still some escape codes that are not implemented.

## Downloads

* [Onion i386](http://www.coralbits.com/onion/onion-i386/)
* [Onion AMD64](http://www.coralbits.com/onion/onion-amd64/)
* [Onion ARM](http://www.coralbits.com/onion/onion-arm/)


