## Installation

Waterbear is pure Javascript. No server-side component is needed. It runs as a single-page webapp, but for loading examples it does need to be run from a webserver, not just opened up from the filesystem (i.e., if the URL starts with file:/// you may experience problems).

The fastest way to get it running under a webserver, once you have the files on your local machine, is to switch into the waterbear directory and start up a python webserver like so:

```
In Python 2:
python -m SimpleHTTPServer
```
```
In Python 3:
python -m http.server
```

That will give you a webserver for static files, running by default on port 8000, so in your browser go to http://localhost:8000/

The waterbear files are concatenated together, to minimize downloads and connections, so when you make changes to any of the files you will need to run the build step (which also validates the waterbear language scripts). Again, from the waterbear directory:

```
bin/build
```

If that step gives any errors, they will have to be addressed before progressing.
