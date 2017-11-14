A list of libraries for AsyncIO is available on PyPI with [Framework::AsyncIO](https://pypi.python.org/pypi?:action=browse&show=all&c=633) classifier.

# Alternative event loop implementations #

  * [uvloop](https://github.com/magicstack/uvloop): Ultra fast implementation of asyncio event loop on top of libuv. Read more about uvloop [here](http://magic.io/blog/uvloop-blazing-fast-python-networking/).
  * [async-tokio](https://github.com/PyO3/tokio): Asyncio event loop implementation, written in Rust language

# Libraries #

  * [aiofiles](https://github.com/Tinche/aiofiles/): File support for asyncio
  * [aiocache](https://github.com/argaen/aiocache): Caching for asyncio with multiple backends (framework agnostic)
  * [aiorwlock](https://pypi.python.org/pypi/aiorwlock): Read write lock for asyncio
  * [aioutils](https://pypi.python.org/pypi/aioutils): Python3 Asyncio Utils, Group (like gevent.pool.Group), Pool (like gevent.pool.Pool), Bag and OrderedBag
  * [tasklocals](https://github.com/vkryachko/tasklocals): Task-local variables
  * [janus](https://github.com/aio-libs/janus): Thread-safe asyncio-aware queue
  * [asyncio_extras](https://pypi.python.org/pypi/asyncio_extras): asynchronous generator/context manager support, thread pool integration, async file operations and more
  * [paco](https://github.com/h2non/paco): Small utility library for coroutine-driven asynchronous programming
  * [aioconsole](https://github.com/vxgmichel/aioconsole): Asynchronous console and interfaces for asyncio
  * [aiostream](https://github.com/vxgmichel/aiostream): Generator-based operators for asynchronous iteration

## Unit testing ##

  * [asynctest](https://github.com/Martiusweb/asynctest/): Enhance the standard unittest package for testing asyncio libraries
  * [pytest-asyncio](https://github.com/pytest-dev/pytest-asyncio): Pytest support for asyncio

# Protocols implementations #

## Clients ##

  * **AMQP**:
      * [aioamqp](https://github.com/Polyconseil/aioamqp): AMQP implementation using asyncio (Used by RabbitMQ)
      * [QBroker](https://github.com/M-o-a-T/qbroker): easy-to-use library based on aioamqp, for pub/sub and RPC
  * **AMI**: [panoramisk](https://panoramisk.readthedocs.org/), a library to play with Asterisk's protocols: AMI and FastAGI
  * **Cassandra**: [aiocassandra](https://github.com/wikibusiness/aiocassandra), Simple threaded cassandra wrapper for asyncio
  * **CouchDB**: [aiocouchdb](http://aiocouchdb.readthedocs.org), CouchDB client
  * **DNS**: [aiodns](https://pypi.python.org/pypi/aiodns): Async DNS resolver
  * **ElasticSearch**: 
      * [aioes](http://aioes.readthedocs.org/): ElasticSearch client library
      * [elasticsearch-py-async](https://github.com/elastic/elasticsearch-py-async): aiohttp transport for official elasticsearch-py driver
      * [aioelasticsearch](https://github.com/wikibusiness/aioelasticsearch): aiohttp transport for elasticsearch-py with additional asynchronous interface
  * **Etcd**: [aioetcd](https://github.com/lisael/aioetcd): Coroutine-based etcd client
  * **Google Hangouts**: [hangups](https://github.com/tdryer/hangups): Client for Google Hangouts
  * **HTTP**: [aiohttp.requests](http://aiohttp.readthedocs.org/en/latest/client.html): http client with Requests-like API.
  * **IRC**:
      * [irc3](https://irc3.readthedocs.org/), plugable irc client library based on python's asyncio
      * [bottom](https://github.com/numberoverzero/bottom), asyncio-based rfc2812-compliant IRC Client
  * **Kafka**: [aiokafka](https://github.com/aio-libs/aiokafka): Full featured Kafka client for Kafka 9.0.0+
  * **memcached**: [aiomemcache](https://github.com/fafhrd91/aiomemcache), minimal memcached client
  * **MongoDB**: 
      * [Motor](https://motor.readthedocs.org/), official async MongoDB driver
      * [asyncio-mongo](https://bitbucket.org/mrdon/asyncio-mongo), MongoDB driver (ported from Twisted)
  * **MPD**: [aiompd](https://github.com/zzzsochi/aiompd), Music Player Daemon client for AsyncIO
  * **MySQL**: [aiomysql](https://github.com/aio-libs/aiomysql), MySQL driver
  * **ODBC**: [aioodbc](https://github.com/aio-libs/aioodbc), ODBC client on top of pyodbc, works only with python 3.5+
  * **PostgreSQL**:
      * [aiopg](http://aiopg.readthedocs.org/), PostgreSQL client library built on top of psycopg2
      * [aiopg8000](https://github.com/realazthat/aiopg8000), A Pure-Python PostgreSQL driver for AsyncIO
      * [asyncpg](https://github.com/MagicStack/asyncpg), A fast PostgreSQL Database Client Library for Python/asyncio
  * **Prometheus**: [prometheus_async](https://prometheus-async.readthedocs.io/en/stable/) adds support for asynchronous frameworks to the official Python client for the Prometheus metrics and monitoring system.
  * **PySerial**: [asyncserial](https://github.com/m-labs/asyncserial): asyncio support for pySerial
  * **Redis**:
      * [asyncio-redis](http://asyncio-redis.readthedocs.org/), Redis client with pubsub support
      * [aioredis](http://aioredis.readthedocs.org/), Yet another Redis client
  * **Riak**: [aioriak](https://github.com/rambler-digital-solutions/aioriak): Python asyncio client for Riak
  * **Slack** [aioslacker](https://github.com/wikibusiness/aioslacker): slacker wrapper for asyncio
  * **SIP**: [aiosip](https://github.com/Eyepea/aiosip): SIP support for AsyncIO
  * **Socks**: [aiosocks](https://github.com/nibrag/aiosocks): SOCKS proxy client for asyncio and aiohttp
  * **SSH**: [AsyncSSH](https://github.com/ronf/asyncssh): SSH client and server implementation
  * **WebSockets**: [aiohttp.ws_connect](http://aiohttp.readthedocs.org/en/latest/client_websockets.html): WebSockets client
  * **XMPP (Jabber)**: 
      * [slixmpp](http://git.poez.io/slixmpp), SleekXMPP (XMPP Library) fork using asyncio, for poezio, 
      * [aioxmpp](https://github.com/horazont/aioxmpp), from scratch XMPP library for asyncio (alpha)
  * **Zipkin**: [aiozipkin](https://github.com/aio-libs/aiozipkin): Distributed tracing instrumentation for asyncio with zipkin

## Servers ##

  * **FastAGI**: [panoramisk](https://panoramisk.readthedocs.org/), a library to play with Asterisk's protocols: AMI and FastAGI
  * **IRC**: [irc3d](https://github.com/gawel/irc3/tree/master/irc3d), irc server library based on irc3
  * **HTTP**: [aiohttp](https://github.com/KeepSafe/aiohttp): http client and server infrastructure for asyncio
  * **SSH**: [AsyncSSH](https://github.com/ronf/asyncssh): SSH client and server implementation
  * **SMTP/LMTP**: [aiosmtpd](http://aiosmtpd.readthedocs.org/en/latest/): Server implementations and testing frameworks for Simple Mail Transport Protocol and Local Mail Transport Protocol.

# Web Frameworks #

## For classical HTTP/1.1 protocol ##

Looking for WSGI? Read this thread: [WSGI implementation compatible with asyncio?](https://groups.google.com/forum/#!topic/python-tulip/Gs3bZ2AbS9o).

  * [aiohttp.web](http://aiohttp.readthedocs.org/en/latest/web.html): a Flask-like API to build quickly HTTP applications, made by the creators of [aiohttp](https://github.com/KeepSafe/aiohttp)
  * [aiopyramid](https://pypi.python.org/pypi/aiopyramid): Tools for running [pyramid](https://pypi.python.org/pypi/pyramid) using asyncio
  * [aiotraversal](https://github.com/zzzsochi/aiotraversal): Web framework for big complicated applications based on aiohttp
  * [aiowsgi](https://github.com/gawel/aiowsgi): minimalist wsgi server using asyncio
  * [Growler](https://github.com/pyGrowler/Growler): A web framework built on top of aiohttp
  * [interest](https://pypi.python.org/pypi/interest): event-driven web framework on top of aiohttp/asyncio
  * [muffin](https://github.com/klen/muffin): A web framework based on Asyncio stack (early alpha)
  * [nacho](https://github.com/avelino/nacho): web framework
  * [Pulsar](http://pythonhosted.org/pulsar/): Event driven concurrent framework for python. With pulsar you can write asynchronous servers performing one or several activities in different threads and/or processes.
  * [rainfall](https://github.com/mind1master/rainfall): another web framework
  * [sanic](https://github.com/channelcat/sanic): A Flask-like Python 3.5+ web server that's written to go fast.
  * [Vase](https://github.com/vkryachko/Vase): web framework

## For WebSockets ##

  * [aiohttp.web](http://aiohttp.readthedocs.org/en/latest/web.html): a Flask-like API to build quickly HTTP applications, made by the creators of [aiohttp](https://github.com/KeepSafe/aiohttp).
  * [AutobahnPython](https://github.com/tavendo/AutobahnPython): WebSocket and WAMP framework
  * [websockets](https://github.com/aaugustin/websockets): Websockets library
  * [WebSocket-for-Python](https://github.com/Lawouach/WebSocket-for-Python): another websocket library

# ORMs #

  * [aiopg.sa](http://aiopg.readthedocs.org/en/stable/sa.html): support for SQLAlchemy functional SQL layer, based on aiopg
  * [aiomysql.sa](http://aiomysql.readthedocs.org/en/latest/sa.html): support for SQLAlchemy functional SQL layer, based on aiomysql
  * [peewee](https://peewee.readthedocs.org/): [peewee-async](http://peewee-async.readthedocs.org/en/latest/), library providing asynchronous interface powered by asyncio for peewee ORM.
  * [GINO](https://github.com/fantix/gino): lightweight ORM based on asyncpg and SQLAlchemy core

# Integration with other applications #

  * [API-Hour](https://pypi.python.org/pypi/api_hour): Transform easily your AsyncIO server source code (HTTP, SSH, ...) to be multiprocess: it will help to improve the efficency on multi-CPU servers.
  * [Gunicorn](http://www.gunicorn.org/): Gunicorn has gaiohttp worker built on top of aiohttp library

# Applications built with AsyncIO #

* [ktcal2](https://github.com/cr0hn/ktcal2): SSH brute forcer tool and library, using AsyncIO of Python 3.4

# Run asyncio on top of #

  * eventlet: [aioeventlet](http://aioeventlet.readthedocs.org/), asyncio API implemented on top of eventlet
  * gevent: [aiogevent](https://pypi.python.org/pypi/aiogevent), asyncio API implemented on top of gevent

# Adapters for other event loops #

Some people have already written adapters for integrating asyncio with other async I/O frameworks.

  * [eventlet](http://eventlet.net/): [greenio](https://github.com/1st1/greenio), Greenlets support for asyncio (PEP 3156)
  * [gevent](http://www.gevent.org/): [tulipcore](https://github.com/decentfox/tulipcore), run gevent code on top of asyncio, alternative gevent core loop
  * GLib: [gbulb](https://github.com/nathan-hoad/gbulb), event loop based on GLib
  * [libuv](https://github.com/libuv/libuv): [aiouv](https://github.com/saghul/aiouv), an event loop implementation for asyncio based on [pyuv](https://pyuv.readthedocs.org/)
  * Qt: [Quamash](https://github.com/harvimt/quamash), implementation of the PEP 3156 Event-Loop with Qt.
  * [Tornado](https://github.com/tornadoweb/tornado) has [experimental asyncio support](https://groups.google.com/forum/#!topic/python-tulip/hg0HzhoPuFE) built right into it.
  * [ZeroMQ](http://zeromq.org/): 
    * [aiozmq](http://aiozmq.readthedocs.org/), ZeroMQ integration with asyncio
    * [Zantedeschia](https://github.com/takluyver/Zantedeschia), experimental alternative integration between asyncio and ZeroMQ sockets.

# Misc #

  * [aioauth-client](https://github.com/klen/aioauth-client): OAuth1/2 support (authorization, resource's loading)
  * [aiocron](https://github.com/gawel/aiocron/): Crontabs for asyncio
  * [aiomas](http://stefan.sofa-rockers.org/2015/02/13/aiomas/): A library for multi-agent systems and RPC based on asyncio
  * [aiotest](https://bitbucket.org/haypo/aiotest/): test suite to validate an implementation of the asyncio API
  * [aioprocessing](https://github.com/dano/aioprocessing): A Python 3.3+ library that integrates the multiprocessing module with asyncio
  * [blender-asyncio](https://github.com/akloster/blender-asyncio): Asyncio Bridge for Blender Python API
  * [ipython-yf](https://github.com/tecki/ipython-yf):  An ipython extension to make it asyncio compatible
  * [aiogearman](https://github.com/jettify/aiogearman): asyncio [gearman](http://gearman.org/) support. Gearman provides a generic application framework to farm out work to other machines or processes that are better suited to do the work.
  * [aiogear](https://github.com/sardok/aiogear): Yet another gearman protocol implemented in asyncio.
  * Serial port using the serial module, see [using serial port in python3 asyncio](https://stackoverflow.com/questions/21666106/using-serial-port-in-python3-asyncio) at Stackoverflow, serial.Serial can be registered with loop.add\_reader().
  * [async_lru](https://github.com/wikibusiness/async_lru): port of functools.lru_cache to asyncio
  * [GoogleScraper](https://github.com/NikolaiT/GoogleScraper): A Python module to scrape several search engines (like Google, Yandex, Bing, Duckduckgo, Baidu and others) by using proxies (socks4/5, http proxy) and with many different IP's.
  * [aiotasks](https://github.com/cr0hn/aiotasks): A Celery like task manager that distributes Asyncio coroutines.

# Filesystem #

asyncio does **not** support asynchronous operations on the filesystem. Even if files are opened with O\_NONBLOCK, read and write will block.

Read [asynchronous disk I/O](http://blog.libtorrent.org/2012/10/asynchronous-disk-io/) (October 2012 by arvid).

The Linux kernel provides asynchronous operations on the filesystem (aio), but it requires a library and it doesn't scale with many concurrent operations. See [aio](http://lse.sourceforge.net/io/aio.html).

The GNU C library (glibc) implements the POSIX aio interface, but it is implemented with threads. See [aio(7) manual page](http://man7.org/linux/man-pages/man7/aio.7.html).

Recent discussion on the Linux Kernel: [Non-blocking buffered file read operations](http://lwn.net/Articles/612483/) (September 2014).

For now, the workaround is to use [aiofiles](https://github.com/Tinche/aiofiles/) that uses threads to handle files.