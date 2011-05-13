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

* **Some escape codes** There are still some escape codes that are not implemented.
* Better line handling. Currently there is no automatic new line when line overflow, which results on something weird.
* On reconnect, there is no buffer of current state of the terminal, so a terminal redraw has to be requested. Normally that's just a Control-L.
* some more session management: close terminals, some signal when terminal process finishes.

## Downloads

Its recommended that you download libonion and compile oterm yourself, anyway here are statically linked binaries that should work on a proper Linux environment. They are compiled with Ubuntu 11.04, but should work on any other environment.

* [Onion i386](http://www.coralbits.com/oterm/oterm-i386/)
* [Onion AMD64](http://www.coralbits.com/oterm/oterm-amd64/)
* [Onion ARM](http://www.coralbits.com/oterm/oterm-arm/)


