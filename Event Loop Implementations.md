 EventLoop        | Status   | Installation | Requirements
------------------|----------|--------------|-------------
 StreamSelectLoop | stable   | PHP          | None        
 LibEventLoop     | stable   | PECL         | libevent-dev
 LibEvLoop        | stable   | Source       | libev-dev   
 ExtEventLoop     | stable   | PECL         | libevent-dev
 ExtEvLoop           | stable | PECL         | None         
 LibUvLoop        | unstable | Source       | libuv       

Note: Requirements are OS system requirements, usually fulfilled with system package manager. 

Note: For performance consideration see benchmarks like http://libev.schmorp.de/bench.html