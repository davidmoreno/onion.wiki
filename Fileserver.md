# Onion fileserver

There are several versions of fileservers at onion examples. Simplest of them is basic, with just 15 lines of code sports SSL, PAM authentication and directory export. Then there is fileserver, that uses the internal file browser with custom headers and footer, and also allows to upload files. Latest is fileserver_otemplate, that uses a custom fileserver, with otemplate templating, giving all the power to the user to create its own style.

All [these examples](https://github.com/davidmoreno/onion/tree/master/examples) are at the examples subdirectory on the source distribution.

## basic

This is actually a simple example of using builtin handlers. It uses the PAM handler to have authentication against the default PAM rule "login", and then exports current directory. Easy and straight. It also has SSL enabled looking for the key and cert at current directory; which is also exported so its not very wise. Just a fast example that can be very easily customized and/or used.

## fileserver

More complete file server that uses the internal directory export facilities, with a custom footer. This footer adds a file upload field. Also it uses a handler to envelope the directory view, that captures the POSTS and uploads the files.

It also has PAM and SSL, but both can be deactivated with command line parameters.

## fileserver_otemplate

Implements a fileserver using otemplate and custom methods; it uses no builtin handle. For the desired directory creates a dictionary with the files and data, and then renders it using the html template.

It has no SSL nor PAM, but should not be difficult to add it.


