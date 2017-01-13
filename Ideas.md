Phase out arguments re-construction from `cherrypy.process.wspbus` and `cherrypy._cpcompat`. 

* https://github.com/cherrypy/cherrypy/pull/1547
* https://github.com/python/cpython/blob/c30098c8c6014f3340a369a31df9c74bdbacc269/Include/pylifecycle.h#L54
* https://github.com/python/cpython/blob/master/Modules/main.c
* https://github.com/python/cpython/blob/091954cef209598159a202a263a2f8d9def88f09/Include/rename2.h