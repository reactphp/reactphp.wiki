This is a non-exhaustive list of third-party projects using ReactPHP, categorized and sorted by name.

You've created a new component, library or application built on top of ReactPHP? Awesome! Let the world know and add it to this list :)

## API Clients
* [api-clients/github](https://github.com/php-api-clients/github) - Async first Github API client
* [api-clients/pusher](https://github.com/php-api-clients/pusher) - Async first Pusher API client
* [api-clients/rabbitmq-management](https://github.com/php-api-clients/rabbitmq-management) - Async first RabbitMQ Management API client
* [api-clients/travis](https://github.com/php-api-clients/travis) - Async first TravisCI API client
* [api-clients/twitter](https://github.com/php-api-clients/twitter) - Async first Twitter API client
* [api-clients/weather-underground](https://github.com/php-api-clients/weather-underground) - Async first Weather Underground API client
* [api-client-darsky/darksky-client](https://github.com/jorgik1/darksky-client)
* [clue/reactphp-packagist-api](https://github.com/clue/reactphp-packagist-api) - Async access to packagist.org's HTTP API
* [itnelo/reactphp-webdriver](https://github.com/itnelo/reactphp-webdriver) - Async Selenium WebDriver (Grid API client)
* ~~[markwilson/publictweetstream-php](https://github.com/markwilson/publictweetstream-php)~~
* [team-reflex/discord-php](https://github.com/discord-php/DiscordPHP) - Async HTTP and websocket API client for Discord
* [skydiablo/reactphp-unifi-api-client](https://github.com/skydiablo/reactphp-unifi-api-client) - Ubiquiti Unifi Controller API-Client
* [swsn/react-nats](https://codeberg.org/stadtwerke-schwerin/react-nats) Async NATS Core client
* [swsn/react-ldap](https://packagist.org/packages/swsn/react-ldap) Async LDAP client for ReactPHP

## Bitcoin
* [bitwasp/bitcoin-p2p](https://github.com/Bit-Wasp/bitcoin-p2p-php) Bitcoin P2P network bindings
* [bitwasp/stratum](https://github.com/Bit-Wasp/stratum-php) - Bitcoin wallet & mining transport library using Stratum

## Cache implementations
* [seregazhuk/php-react-cache-memcached](https://github.com/seregazhuk/php-react-cache-memcached)
* [WyriHaximus/react-cache-filesystem](https://github.com/wyrihaximus/reactphp-cache-filesystem)
* [WyriHaximus/react-cache-redis](https://github.com/wyrihaximus/reactphp-cache-redis)

## ChatBot
* [badfarm/zanzara](https://github.com/badfarm/zanzara) - Asynchronous PHP Telegram Bot Framework
* [fingerguns83/PHPTwitchBot](https://github.com/fingerguns83/PHPTwitchBot) - Customizable Twitch Chat Bot

## Child Process
* [wyrihaximus/cpu-core-detector](https://github.com/WyriHaximus/php-cpu-core-detector) - Linux only detection of CPU core count
* [wyrihaximus/react-child-process-messenger](https://github.com/WyriHaximus/reactphp-child-process-messenger) - RPC based child process messenger
* [wyrihaximus/react-child-process-closure](https://github.com/WyriHaximus/reactphp-child-process-closure) - Child process child class that is made to run closures passed from the child process' parent
* [wyrihaximus/react-child-process-promise](https://github.com/WyriHaximus/reactphp-child-process-promise) - Run a child process and return the output via a promise
* [wyrihaximus/react-child-process-promise-closure](https://github.com/WyriHaximus/reactphp-child-process-promise-closure) - Run a closure in a child process and return the result via a promise
* [wyrihaximus/react-child-process-pool](https://github.com/WyriHaximus/reactphp-child-process-pool) - Pool child processes, based on `wyrihaximus/react-child-process-messenger`
* [andromeda/react-libuv-process](https://github.com/AndromedaGalaxy/reactphp-libuv-process) - Libuv Child Processes (current alternative to react/child-process for Windows and/or libuv-fans)

## Content Management System
* [Tiki Wiki CMS Groupware](https://doc.tiki.org/Realtime) - A Free and Open Source wiki-based Content Management System implements real-time communication through websockets using RatchetPHP library.

## Coroutines
* ~~[mkjpryor/async](https://bitbucket.org/mkjpryor/async) - Promise-based scheduling (with yield)~~
* [recoil/react](https://github.com/recoilphp/react) - A generator-based coroutine kernel

## Databases
* [friends-of-reactphp/reactphp-mysql](https://github.com/friends-of-reactphp/mysql) - Asynchronous MySQL client
* [clue/reactphp-redis](https://github.com/clue/reactphp-redis) - Async redis client implementation in PHP
* [clue/reactphp-sqlite](https://github.com/clue/reactphp-sqlite) - Async SQLite database process wrapper
* ~~[clue/redis-server](https://github.com/clue/php-redis-server) - A redis server implementation in pure PHP~~
* ~~[jmikola/react-mongodb](https://github.com/jmikola/react-mongodb) - Asynchronous MongoDB client~~
* ~~[nrk/predis-async](https://github.com/nrk/predis-async) - Redis Client~~
* [rask/caphpe](https://github.com/rask/caphpe) - An experimental volatile key-value storage written in PHP
* [seregazhuk/php-react-memcached](https://github.com/seregazhuk/php-react-memcached) - Asynchronous Memcached PHP Client
* ~~[stefanotorresi/influxdb-php-async](https://github.com/stefanotorresi/influxdb-php-async) - An asynchronous client for InfluxDB~~
* ~~[tatikoma/react-cassandra](https://github.com/Tatikoma/react-cassandra) - Performant pure-PHP CQLv4 (Apache Cassandra) sync/async (ReactPHP) library~~
* [tonix-tuft/reactphp-mysql-decorator](https://github.com/tonix-tuft/reactphp-mysql-decorator) - A decorator of the ReactPHP MySQL connection interface which augments its behaviour, e.g. providing binding of associative parameters
* [voryx/PgAsync](https://github.com/voryx/PgAsync) - Async Reactive Postgres Driver
* [skydiablo/reactphp-influxdb](https://github.com/skydiablo/ReactPHPInfluxDB) Simple InfluxDB 2 Client
* [SarafApp/ReactPHP-MySQL-QueryBuilder](https://github.com/SarafApp/ReactPHP-MySQL-QueryBuilder) Easy to use MySQL query builder based on `friends-of-reactphp/mysql`
* [SWSN/react-crate](https://codeberg.org/stadtwerke-schwerin/react-crate) Asynchronous interface to [CrateDB](https://cratedb.com/) via the HTTP API

## HTTP Clients
* [api-clients/transport](https://github.com/php-api-clients/transport) - Middleware infused `clue/buzz-react`
* ~~[clue/reactphp-buzz](https://github.com/clue/reactphp-buzz) - Simple PSR-7 Promise-based HTTP client~~
* [edgetelemetrics/reactphp-http-browser-curl](https://github.com/lucasnetau/reactphp-http-browser-curl) - Async cURL replacement for ReactPHP HTTP Browser (HTTP2/3 support, Timing)
* ~~[khr/react-curl](https://github.com/KhristenkoYura/reactphp-curl) - Async curl client~~
* [php-http/react-adapter](https://github.com/php-http/react-adapter) - Extends React HTTP client capabilities to use PSR-7 through [httplug](http://php-http.org/) project.
* ~~[wyrihaximus/react-guzzle](https://github.com/WyriHaximus/ReactGuzzle) - ReactPHP Adapter for Guzzle 4.x~~
* ~~[wyrihaximus/react-guzzle-ring](https://github.com/WyriHaximus/ReactGuzzleRing) - ReactPHP Handler for Guzzle 5.x (RingPHP)~~
* ~~[wyrihaximus/react-guzzle-psr7](https://github.com/WyriHaximus/react-guzzle-psr7) - ReactPHP Handler for Guzzle 6.x~~
* [shuchkin/react-http-client](https://github.com/shuchkin/react-http-client) - Simple ReactPHP HTTP client

## HTTP Middleware
* [`christoph-kluge/reactphp-http-cors-middleware`](https://github.com/christoph-kluge/reactphp-http-cors-middleware) - Add the ability to handle CORS
* [`christoph-kluge/reactphp-http-response-compression-middleware`](https://github.com/christoph-kluge/reactphp-http-response-compression-middleware) - Add default (gzip, deflate) and customisable compressions algos to the response
* [`for/http-middleware-psr15-adapter`](https://github.com/friends-of-reactphp/http-middleware-psr15-adapter) - PSR-15 middleware adapter
* [`wyrihaximus/react-http-middleware-clear-body`](https://github.com/WyriHaximus/reactphp-http-middleware-clear-body) - Middleware that removes the raw body from the request
* [`wyrihaximus/react-http-middleware-custom-request-body-parsers`](https://github.com/WyriHaximus/reactphp-http-middleware-custom-request-body-parsers) - Custom request body parsers middleware
* [`wyrihaximus/react-http-middleware-html-compress`](https://github.com/WyriHaximus/reactphp-http-middleware-html-compress) - Middleware that compresses HTML response bodies
* [`wyrihaximus/react-http-middleware-response-cache`](https://github.com/WyriHaximus/reactphp-http-middleware-response-cache) - Response caching middleware
* [`wyrihaximus/react-http-middleware-session`](https://github.com/wyrihaximus/reactphp-http-middleware-session) - Session handling middleware
* [`wyrihaximus/react-http-middleware-webroot-preload`](https://github.com/WyriHaximus/reactphp-http-middleware-webroot-preload) - Serve static files from a webroot
* [`wyrihaximus/react-http-middleware-with-headers`](https://github.com/WyriHaximus/reactphp-http-middleware-with-headers) - Add headers to responses, for example overwrite the default `X-Powered-By`.
* [`voryx/websocketmiddleware`](https://github.com/voryx/WebSocketMiddleware) - WebSocket middleware

## GUI
* [clue/reactphp-zenity](https://github.com/clue/reactphp-zenity) - Build graphical desktop (GUI) applications in PHP
* [ardillo/loop](https://github.com/ardillo-php/loop) - Event Loop for [Ardillo](https://ardillo.dev) for building cross-platform desktop applications (requires the [Ardillo extension](https://github.com/ardillo-php/ext))

## Logging
* [wyrihaximus/react-child-process-psr-3](https://github.com/WyriHaximus/reactphp-child-process-psr-3) - Wrap monolog inside a child process and present it as PSR-3 logger
* [wyrihaximus/react-psr-3-loggly](https://github.com/WyriHaximus/reactphp-psr-3-loggly) - PSR-3 Loggly logger, build on `react/http-client`
* [wyrihaximus/react-psr-3-stdio ](https://github.com/WyriHaximus/reactphp-psr-3-stdio) - PSR-3 logger that logs to STDOUT, build on `clue/stdio-react`

## Network Utilities
* [apisearch-io/react-socket-middleware-finite-server](https://github.com/apisearch-io/finite-server) - Make a n-limited iterations server, and kill your server gracefuly
* [binsoul/net-mqtt-client-react](https://github.com/binsoul/net-mqtt-client-react) - Asynchronous MQTT client
* ~~[clue/icmp-react](https://github.com/clue/php-icmp-react) - Binding for ICMP (ping)~~
* [clue/reactphp-connection-manager-extra](https://github.com/clue/reactphp-connection-manager-extra) - Extra connection managers
* [clue/reactphp-http-proxy](https://github.com/clue/reactphp-http-proxy) - Async HTTP CONNECT proxy server connector
* [clue/reactphp-mdns](https://github.com/clue/reactphp-mdns) - Async multicast DNS (mDNS) resolver
* [clue/reactphp-multicast](https://github.com/clue/reactphp-multicast) - Event-driven multicast UDP messages
* [clue/reactphp-socks](https://github.com/clue/reactphp-socks) - Async SOCKS tunnel proxy client and server
* [clue/reactphp-ssdp](https://github.com/clue/reactphp-ssdp) - UPnP's Simple Service Discovery Protocol (SSDP)
* [clue/reactphp-ssh-proxy](https://github.com/clue/reactphp-ssh-proxy) - Async SSH proxy server connector
* ~~[clue/socket-react](https://github.com/clue/php-socket-react) - Binding for low level sockets (ext-sockets)~~
* ~~[clue/wol-react](https://github.com/clue/php-wake-on-lan-react) - Turn on PCs with Wake-on-LAN (WOL)~~
* [edgetelemetrics/reactphp-dns-over-https-client](https://github.com/lucasnetau/reactphp-dns-over-https-client) - DNS over HTTPS (DoH) Executor for ReactPHP/DNS
* ~~[maciejmrozinski/reactphp-varnish-esi-booster](https://github.com/maciejmrozinski/reactphp-varnish-esi-booster) - Varnish Esi Booster is an asynchronous, PSR-7 and PSR-15 compatible middleware~~
* ~~[rithis-archive/find-your-domain](https://github.com/rithis-archive/find-your-domain) - Domain name finder~~
* ~~[RobinvdVleuten/react-nntp](https://github.com/RobinvdVleuten/react-nntp)~~
* ~~[tatikoma/react-mst](https://github.com/Tatikoma/react-mst) - TCP transport layer for microservices communications~~
* ~~[umpirsky/wisdom](https://github.com/umpirsky/wisdom) - Domain availability checker~~
* [williameggers/reactphp-ssh-client](https://github.com/williameggers/reactphp-ssh-client) - SSH client

## Shell
* [clue/reactphp-shell](https://github.com/clue/reactphp-shell) - Async commands within any interactive shell command
* [clue/reactphp-stdio](https://github.com/clue/reactphp-stdio) - Async command line interfaces (CLI)
* ~~[clue/readline-react](https://github.com/clue/php-readline-react) - Async binding for the readline extension~~
* [chemem/php-concurrently](https://github.com/ace411/php-concurrently) - A PHP version of [concurrently](https://npmjs.com/package/concurrently) written atop ReactPHP and RxPHP.

## Servers/Services
* ~~[bergie/dnode-php](https://github.com/bergie/dnode-php) - DNode Protocol~~
* [cboden/Ratchet](https://github.com/cboden/Ratchet) - WebSocket Server
* ~~[clue/psocksd](https://github.com/clue/psocksd) - Async PHP SOCKS server daemon~~
* ~~[clue/socks-server](https://github.com/clue/php-socks-server) - Async SOCKS tunnel proxy server~~
* ~~[evan108108/react-mongrel2](https://github.com/evan108108/React-Mongrel2)~~
* [leproxy/leproxy](https://github.com/leproxy/leproxy) - LeProxy HTTP/SOCKS proxy server
* [Nekland/Woketo](https://github.com/Nekland/Woketo) - WebSocket Server
* ~~[phergie](http://phergie.org) - IRC Bot~~
* [php-pm/php-pm](https://github.com/php-pm/php-pm) - CLI process manager for Request-Response PHP Applications
* ~~[sam-it/react-smtp](https://github.com/SAM-IT/react-smtp) - SMTP Server that uses PSR-7 interface to model email messages.~~
* ~~[wyrihaximus/phunin-node](https://github.com/WyriHaximus/PhuninNode) - munin-node in PHP~~
* [phpbg/mini-httpd](https://github.com/phpbg/mini-httpd) - Small HTTP server framework
* [phpbg/rtsp](https://github.com/phpbg/rtsp) - Basic RTSP 1.0 server built on top of react
* [rocketman/spoa-php](https://github.com/rocketman/spoa-php) - HAProxy Stream Processing Offload Agent (SPOA)
* [rtckit/react-esl](https://github.com/rtckit/reactphp-esl) - Async FreeSWITCH Event Socket Layer (ESL) library
* [rtckit/eqivo](https://github.com/rtckit/eqivo) - Programmable Voice/Telephony API Platform
* [swsn/react-radius](https://codeberg.org/stadtwerke-schwerin/ReactRadius.git) - RADIUS server & client Framework
* [volker.von.hoesslin/reactphp-dhcp-server](https://codeberg.org/volker.von.hoesslin/reactphp-dhcp-server) - Async reactPHP DHCP Server
* [williameggers/reactphp-ssh-server](https://github.com/williameggers/reactphp-ssh-server) - Standalone, event-driven SSH Server
* [volker.von.hoesslin/reactphp-dns-server](https://codeberg.org/volker.von.hoesslin/reactphp-dns-server) Async reactPHP DNS Server

## Service Clients
* [clue/reactphp-ami](https://github.com/clue/reactphp-ami) - Event-driven access to the Asterisk Manager Interface (AMI)
* ~~[clue/bitbake-react](https://github.com/clue/php-bitbake-react) - Async access to your bitbake build shell~~
* [clue/reactphp-docker](https://github.com/clue/reactphp-docker) - Async/streaming Docker container API
* [clue/reactphp-quassel](https://github.com/clue/reactphp-quassel) - Event-driven access to your Quassel IRC core
* [clue/reactphp-soap](https://github.com/clue/reactphp-soap) - Async SOAP WebService client
* ~~[clue/solusvm-api-react](https://github.com/clue/php-solusvm-api-react) - Use the SolusVM API to manage your VPS box~~
* ~~[clue/viewvc-api-react](https://github.com/clue/php-viewvc-api-react) - Async access to ViewVC Subversion/CVS web~~
* [ratchetphp/Pawl](https://github.com/ratchetphp/Pawl) - WebSocket client
* [shuchkin/react-smtp-client](https://github.com/shuchkin/react-smtp-client) - SMTP client to send a simple email
* [bzikarsky/gearman-async](https://github.com/bzikarsky/gearman-async) - Gearman
* [clue/reactphp-mq](https://github.com/clue/reactphp-mq) - Mini Queue, the lightweight in-memory MQ
* [jakubkulhan/bunny](https://github.com/jakubkulhan/bunny) - Performant pure-PHP AMQP (RabbitMQ) sync/async (ReactPHP) library
* [stadtwerke-schwerin/Keymile-KOAP-Protocol](https://codeberg.org/stadtwerke-schwerin/Keymile-KOAP-Protocol) - Client library for Keymile MileGate MSAN devices

## Stream Utilities
* [clue/reactphp-csv](https://github.com/clue/reactphp-csv) - Streaming CSV (Comma-Separated Values) parser and encoder
* [clue/reactphp-flux](https://github.com/clue/reactphp-flux) - Stream processor to concurrently do many things at once
* [clue/reactphp-ndjson](https://github.com/clue/reactphp-ndjson) - Streaming newline delimited JSON (NDJSON) parser and encoder
* [clue/reactphp-tar](https://github.com/clue/reactphp-tar) - Streaming TAR file format decoder
* [clue/reactphp-utf8](https://github.com/clue/reactphp-utf8) - Streaming UTF-8 parser
* [clue/reactphp-zlib](https://github.com/clue/reactphp-zlib) - Streaming ZLIB/DEFLATE/GZIP (de)compressor
* [wyrihaximus/react-stream-base64](https://github.com/WyriHaximus/reactphp-stream-base64) - Base64 encode or decode any readable or writable stream
* [wyrihaximus/react-stream-hash](https://github.com/WyriHaximus/reactphp-stream-hash) - Hash any given readable or writable stream
* [wyrihaximus/react-stream-json](https://github.com/WyriHaximus/reactphp-stream-json) - Incremental JSON stream
* [rakdar/reactphp-csv](https://github.com/Rakdar/reactphp-csv) - CSV reader and writer (using php-internal ```fputcsv()``` & ```fgetcsv()```)

## Promise Utilities
* [choval/async](https://github.com/choval/async) - A library to ease handling promises in ReactPHP (use yield like await)
* [clue/reactphp-block](https://github.com/clue/reactphp-block) - Integrate async code with blocking code
* [esroyo/reactphp-block-settle](https://gitlab.expoteca.com/esroyo/reactphp-block-settle) - Integrate async code with blocking code (settle functionality)
* [cubetools/react-settle-promise](https://github.com/EmchBerger/react-settle-promise) - Settle function for react/promise
* [seregazhuk/react-promise-testing](https://github.com/seregazhuk/php-react-promise-testing) - Set of assertions for unit-testing promises

## Utilities
* [clue/reactphp-term](https://github.com/clue/reactphp-term) - Streaming terminal emulator
* ~~[mkraemer/react-inotify](https://github.com/mkraemer/react-inotify)~~
* ~~[mkraemer/react-pcntl](https://github.com/mkraemer/react-pcntl) - Basic PCNTL bindings for ReactPHP~~
* [Pulp-tool/pulp-cli](https://github.com/Pulp-tool/pulp-cli/) - Gulp inspired project build tool / asset pipeline
* [wyrihaximus/react-event-loop-inspector](https://github.com/WyriHaximus/reactphp-event-loop-inspector) - Inspect what is going on inside the event-loop
* [wyrihaximus/react-event-loop-inspector-f42](https://github.com/WyriHaximus/reactphp-event-loop-inspector-f42) - Keep an eye on how much IO data is going through streams
* [wyrihaximus/react-event-loop-inspector-f42-bunny](https://github.com/WyriHaximus/reactphp-event-loop-inspector-f42-bunny) - `wyrihaximus/react-event-loop-inspector-f42-bunny` bindings for Bunny
* [esroyo/backoff-async](https://gitlab.expoteca.com/esroyo/php-backoff-async) - Retry functionality with multiple backoff strategies
* [rtckit/react-redlock](https://github.com/rtckit/reactphp-redlock) - Asynchronous distributed locks powered by ReactPHP and Redis
* [skydiablo/sky-ttl-list](https://github.com/skydiablo/SkyTtlList) - Array Interface with TTL for every element
* [swsn/react-proxy-protocol](https://codeberg.org/stadtwerke-schwerin/react-proxy-protocol) - PROXY protocol v1/v2 decoder/encoder

## Misc
* ~~[apisearch](http://apisearch.io) - Search service based on ReactPHP~~
* [beaucollins/phluid-php](https://github.com/beaucollins/phluid-php) - Microframework
* [dpovshed/octopus](https://github.com/dpovshed/octopus) - Sitemap.xml checker
* [eole-io/sandstone](https://github.com/eole-io/sandstone) - Silex RestApi with Websockets
* ~~[ianbarber/eep-php](https://github.com/ianbarber/eep-php)~~
* ~~[jolicode/php-ar-drone](https://github.com/jolicode/php-ar-drone) - AR-Drone~~
* [mcustiel/phiremock](https://github.com/mcustiel/phiremock) - HTTP requests mocker and stubber
* [sculpin](http://sculpin.io) - Static Site Generator
* [phpbg/watchtv](https://github.com/phpbg/watchtv) - Watch TV (IP TV server made with react php)
* [maliknaik16/crimson](https://github.com/maliknaik16/crimson) - Handles HTTP request in a clean way.
* [andromeda/react-libuv-filesystem](https://github.com/AndromedaGalaxy/reactphp-libuv-filesystem) - Libuv filesystem adapter and watcher for `react/filesystem`
* [nivpenso/react-file-watcher](https://github.com/nivpenso/react-file-watcher) - An filewatcher abstraction based on reactphp implementing the extensions interfaces.
* [chemem/asyncify](https://github.com/ace411/asyncify) - A simple PHP library that runs your synchronous PHP functions asynchronously.

## Games
* [davidnurdin/sonicGamePhp](https://github.com/davidnurdin/sonicGamePhp) - Sonic the Hedgehog (Master System) fan remake written in PHP with SDL2 and a ReactPHP game loop, also playable in the browser (WebAssembly) with online multiplayer