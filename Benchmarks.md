These benchmarks were performed with the code as of Nov 24, 2015.

The goal of these tests are to get a general picture of the IO performance of Perfect Server in the following scenarios:

1. Perfect Server HTTP serving static files.
2. Apache serving static files in order to compare with Perfect Server HTTP.
3. Perfect Server HTTP serving a simple "do nothing" mustache template file.
4. Apache with mod_perfect connecting to Perfect Server FastCGI serving a simple "do nothing" mustache template file.

All tests were done with Apache Bench (ab). Server and client were on different machines which were connected directly to each other via ethernet cable. Each test was performed 5 times and the results were averaged. Also included is the full ab output for a test which was indicative of the overall performance. The tests were run with -n 3000 -c 20; 3000 requests with a concurrency level of 20.

Server
-------
MacBook Pro (Retina, 15-inch, Early 2013), 2.8 GHz Intel Core i7, 16 GB 1600 MHz DDR3

Client
-------
Mac mini (Late 2012), 2.3 GHz Intel Core i7, 16 GB 1600 MHz DDR3

Perfect Server HTTP (stand alone server)
------------------------------------
Avg. requests per second over 5 runs: **9051.7**

Apache 2.4
------------------------------------
Avg. requests per second over 5 runs: **9268.74**

Perfect Server HTTP serving mustache file
------------------------------------
Avg. requests per second over 5 runs: **4162.782**

Perfect Server FastCGI through Apache 2.4 and mod_perfect serving mustache file
------------------------------------
Avg. requests per second over 5 runs: **2449.42**

Full ab Output
--

Perfect Server HTTP (stand alone server)
------------------------------------
	$ ab -n 3000 -c 20 http://169.254.106.117:8181/test.html
	This is ApacheBench, Version 2.3 <$Revision: 1663405 $>
	Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
	Licensed to The Apache Software Foundation, http://www.apache.org/
	
	Benchmarking 169.254.106.117 (be patient)
	Completed 300 requests
	Completed 600 requests
	Completed 900 requests
	Completed 1200 requests
	Completed 1500 requests
	Completed 1800 requests
	Completed 2100 requests
	Completed 2400 requests
	Completed 2700 requests
	Completed 3000 requests
	Finished 3000 requests
	
	
	Server Software:        
	Server Hostname:        169.254.106.117
	Server Port:            8181
	
	Document Path:          /test.html
	Document Length:        2050 bytes
	
	Concurrency Level:      20
	Time taken for tests:   0.333 seconds
	Complete requests:      3000
	Failed requests:        0
	Total transferred:      6348000 bytes
	HTML transferred:       6150000 bytes
	Requests per second:    9002.95 [#/sec] (mean)
	Time per request:       2.221 [ms] (mean)
	Time per request:       0.111 [ms] (mean, across all concurrent requests)
	Transfer rate:          18603.76 [Kbytes/sec] received
	
	Connection Times (ms)
				  min  mean[+/-sd] median   max
	Connect:        0    1   0.3      1       4
	Processing:     1    1   0.4      1       4
	Waiting:        1    1   0.3      1       4
	Total:          1    2   0.5      2       5
	
	Percentage of the requests served within a certain time (ms)
	  50%      2
	  66%      2
	  75%      2
	  80%      2
	  90%      2
	  95%      3
	  98%      4
	  99%      4
	 100%      5 (longest request)


Apache 2.4
------------------------------------
	$ ab -n 3000 -c 20 http://169.254.106.117/test.html
	This is ApacheBench, Version 2.3 <$Revision: 1663405 $>
	Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
	Licensed to The Apache Software Foundation, http://www.apache.org/
	
	Benchmarking 169.254.106.117 (be patient)
	Completed 300 requests
	Completed 600 requests
	Completed 900 requests
	Completed 1200 requests
	Completed 1500 requests
	Completed 1800 requests
	Completed 2100 requests
	Completed 2400 requests
	Completed 2700 requests
	Completed 3000 requests
	Finished 3000 requests
	
	
	Server Software:        Apache/2.4.16
	Server Hostname:        169.254.106.117
	Server Port:            80
	
	Document Path:          /test.html
	Document Length:        2050 bytes
	
	Concurrency Level:      20
	Time taken for tests:   0.317 seconds
	Complete requests:      3000
	Failed requests:        0
	Total transferred:      6924000 bytes
	HTML transferred:       6150000 bytes
	Requests per second:    9453.34 [#/sec] (mean)
	Time per request:       2.116 [ms] (mean)
	Time per request:       0.106 [ms] (mean, across all concurrent requests)
	Transfer rate:          21306.95 [Kbytes/sec] received
	
	Connection Times (ms)
				  min  mean[+/-sd] median   max
	Connect:        0    1   0.1      1       2
	Processing:     1    1   0.2      1       4
	Waiting:        1    1   0.2      1       4
	Total:          2    2   0.2      2       5
	
	Percentage of the requests served within a certain time (ms)
	  50%      2
	  66%      2
	  75%      2
	  80%      2
	  90%      2
	  95%      2
	  98%      3
	  99%      3
	 100%      5 (longest request)

Perfect Server HTTP serving mustache
------------------------------------
	$ ab -n 3000 -c 20 http://169.254.106.117:8181/test.mustache
	This is ApacheBench, Version 2.3 <$Revision: 1663405 $>
	Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
	Licensed to The Apache Software Foundation, http://www.apache.org/
	
	Benchmarking 169.254.106.117 (be patient)
	Completed 300 requests
	Completed 600 requests
	Completed 900 requests
	Completed 1200 requests
	Completed 1500 requests
	Completed 1800 requests
	Completed 2100 requests
	Completed 2400 requests
	Completed 2700 requests
	Completed 3000 requests
	Finished 3000 requests
	
	
	Server Software:        
	Server Hostname:        169.254.106.117
	Server Port:            8181
	
	Document Path:          /test.mustache
	Document Length:        2050 bytes
	
	Concurrency Level:      20
	Time taken for tests:   0.722 seconds
	Complete requests:      3000
	Failed requests:        0
	Total transferred:      6273000 bytes
	HTML transferred:       6150000 bytes
	Requests per second:    4153.71 [#/sec] (mean)
	Time per request:       4.815 [ms] (mean)
	Time per request:       0.241 [ms] (mean, across all concurrent requests)
	Transfer rate:          8481.84 [Kbytes/sec] received
	
	Connection Times (ms)
				  min  mean[+/-sd] median   max
	Connect:        0    0   0.1      0       2
	Processing:     2    4   0.9      4      13
	Waiting:        2    4   0.9      4      13
	Total:          3    5   0.9      5      13
	
	Percentage of the requests served within a certain time (ms)
	  50%      5
	  66%      5
	  75%      5
	  80%      5
	  90%      6
	  95%      6
	  98%      7
	  99%      8
	 100%     13 (longest request)

Perfect Server FastCGI through Apache 2.4 and mod_perfect serving mustache
------------------------------------
	$ ab -n 3000 -c 20 http://169.254.106.117/test.mustache
	This is ApacheBench, Version 2.3 <$Revision: 1663405 $>
	Copyright 1996 Adam Twiss, Zeus Technology Ltd, http://www.zeustech.net/
	Licensed to The Apache Software Foundation, http://www.apache.org/
	
	Benchmarking 169.254.106.117 (be patient)
	Completed 300 requests
	Completed 600 requests
	Completed 900 requests
	Completed 1200 requests
	Completed 1500 requests
	Completed 1800 requests
	Completed 2100 requests
	Completed 2400 requests
	Completed 2700 requests
	Completed 3000 requests
	Finished 3000 requests
	
	
	Server Software:        Apache/2.4.16
	Server Hostname:        169.254.106.117
	Server Port:            80
	
	Document Path:          /test.mustache
	Document Length:        2050 bytes
	
	Concurrency Level:      20
	Time taken for tests:   1.264 seconds
	Complete requests:      3000
	Failed requests:        0
	Total transferred:      6564000 bytes
	HTML transferred:       6150000 bytes
	Requests per second:    2372.72 [#/sec] (mean)
	Time per request:       8.429 [ms] (mean)
	Time per request:       0.421 [ms] (mean, across all concurrent requests)
	Transfer rate:          5069.84 [Kbytes/sec] received
	
	Connection Times (ms)
				  min  mean[+/-sd] median   max
	Connect:        0    0   0.1      0       1
	Processing:     5    8   0.7      8      14
	Waiting:        5    8   0.7      8      14
	Total:          6    8   0.7      8      15
	
	Percentage of the requests served within a certain time (ms)
	  50%      8
	  66%      9
	  75%      9
	  80%      9
	  90%      9
	  95%     10
	  98%     10
	  99%     10
	 100%     15 (longest request)