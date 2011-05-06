libonion has session support.

On this stage of development it is just on memory sessions, so when the process finishes, all sessions are lost.

## Use of the sessions

On any request the user can ask for a session dictionary or directly for a session value:

`const char *onion_request_get_session(onion_request *request, const char *key);` returns the value of the session for that key. As this can be quite limiting, and more direct access to the session dictionary may be needed code can also ask for the session dict. 

Session dictionary is uses as a normal dictionary, but as it has the session data many threads may want to access the same data at the same time. Because of that programmer must take care of using `onion_lock_read`, `onion_lock_write` and `onion_unlock` where appropriate.

This session dict must not be directly freed, but through `onion_request_session_free`.

## Cookies

Sessions are matched using cookies, carrying a random string, and currently there is no *cookie authenticity* test. This means that there is no data leak from the user data to the browser, but if an attacker can get access to such cookie, for the live of the session it can impersonate the user.  There is no way for libonion that this cookie did not originate on the users browser.

If you know a way to implement a reliable *cookie authenticity* test, please contact me at dmoreno@coralbits.com.

