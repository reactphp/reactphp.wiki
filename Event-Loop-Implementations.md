 EventLoop        | Status   | Installation | Requirements
------------------|----------|--------------|-------------
 StreamSelectLoop | stable   | PHP          | None        
 LibEventLoop     | stable   | PECL         | libevent-dev
 LibEvLoop        | stable   | PECL         | libev-dev   
 ExtEventLoop     | stable   | PECL         | libevent-dev
 ExtEvLoop        | stable   | PECL         | None         
 LibUvLoop        | unstable | Source       | libuv       
 [ReactAdapter](https://amphp.org/react-adapter/) | stable | Composer | [see here](https://amphp.org/amp/event-loop/#implementations)

Note: Requirements are OS system requirements, usually fulfilled with system package manager. 

Note: For performance consideration see benchmarks like http://libev.schmorp.de/bench.html