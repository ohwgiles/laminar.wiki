### Dependencies
* [Cap'n Proto](https://capnproto.org/) for RPC and its asynchronous event loop library
* [Websocket++](http://www.zaphoyd.com/websocketpp) for the HTTP/Websocket interface
* [SQLite](https://www.sqlite.org/) for storing past build data
* [Boost](http://www.boost.org/): `filesystem` (may be removed in the future) and `multiindex` (header-only)

### Build steps
    $ git clone https://github.com/ohwgiles/laminar.git
    $ mkdir path/to/build && cd path/to/build
    $ cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/ path/to/source
    $ make

Would be great to have some distribution specific packages at some point