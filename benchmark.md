## Benchmarking with Cache enabled

### All products endpoint

wrk -t2 -c10 -d30s --latency http://13.207.188.150/api/product
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    85.17ms   48.38ms 227.61ms   73.53%
    Req/Sec    59.94     25.97   141.00     64.50%
  Latency Distribution
     50%   55.53ms
     75%  131.53ms
     90%  157.51ms
     99%  179.65ms
  3532 requests in 30.03s, 21.30MB read
Requests/sec:    117.60
Transfer/sec:    726.29KB

wrk -t8 -c50 -d30s --latency http://13.207.188.150/api/product
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   150.25ms   60.74ms 472.14ms   60.80%
    Req/Sec    40.63     20.55   110.00     65.03%
  Latency Distribution
     50%  172.10ms
     75%  200.64ms
     90%  209.49ms
     99%  230.62ms
  9549 requests in 30.03s, 57.59MB read
Requests/sec:    317.98
Transfer/sec:      1.92MB

  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   148.82ms   61.34ms 315.13ms   60.60%
    Req/Sec    40.83     20.18   110.00     64.98%
  Latency Distribution
     50%  172.35ms
     75%  199.08ms
     90%  208.66ms
     99%  225.78ms
  9642 requests in 30.03s, 58.15MB read
Requests/sec:    321.04
Transfer/sec:      1.94MB

wrk -t8 -c100 -d30s --latency http://13.207.188.150/api/product
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   205.04ms  104.24ms   1.32s    78.87%
    Req/Sec    63.07     35.56   174.00     62.19%
  Latency Distribution
     50%  202.57ms
     75%  211.10ms
     90%  233.99ms
     99%  787.61ms
  14590 requests in 30.06s, 88.00MB read
Requests/sec:    485.30
Transfer/sec:      2.93MB

  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   183.46ms   51.23ms 667.72ms   80.14%
    Req/Sec    65.90     35.17   180.00     62.22%
  Latency Distribution
     50%  201.05ms
     75%  209.27ms
     90%  217.79ms
     99%  254.74ms
  15614 requests in 30.04s, 94.17MB read
Requests/sec:    519.84
Transfer/sec:      3.14MB

wrk -t8 -c200 -d30s --latency http://13.207.188.150/api/product
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   330.73ms   66.76ms   1.14s    82.64%
    Req/Sec    76.20     42.66   230.00     61.66%
  Latency Distribution
     50%  308.15ms
     75%  385.93ms
     90%  395.33ms
     99%  435.37ms
  18045 requests in 30.03s, 108.83MB read
Requests/sec:    600.88
Transfer/sec:      3.62MB

  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   419.92ms  222.94ms   1.80s    89.73%
    Req/Sec    67.94     45.33   222.00     61.41%
  Latency Distribution
     50%  384.05ms
     75%  412.30ms
     90%  650.20ms
     99%    1.30s
  14983 requests in 30.04s, 90.37MB read
  Socket errors: connect 0, read 0, write 0, timeout 3
Requests/sec:    498.83
Transfer/sec:      3.01MB

  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   333.31ms   67.51ms   1.35s    83.63%
    Req/Sec    75.81     42.62   210.00     61.86%
  Latency Distribution
     50%  362.12ms
     75%  387.06ms
     90%  396.20ms
     99%  456.03ms
  17919 requests in 30.04s, 108.08MB read
Requests/sec:    596.58
Transfer/sec:      3.60MB

wrk -t8 -c500 -d30s --latency http://13.207.188.150/api/product
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   721.28ms  142.90ms   1.99s    84.40%
    Req/Sec    76.22     49.36   292.00     68.24%
  Latency Distribution
     50%  673.60ms
     75%  789.66ms
     90%  858.60ms
     99%    1.29s
  17780 requests in 30.04s, 107.35MB read
  Socket errors: connect 0, read 0, write 0, timeout 702
Requests/sec:    591.80
Transfer/sec:      3.57MB

  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   704.19ms  150.17ms   1.99s    81.92%
    Req/Sec    74.47     46.31   320.00     69.09%
  Latency Distribution
     50%  668.23ms
     75%  709.98ms
     90%  855.35ms
     99%    1.31s
  17578 requests in 30.05s, 106.36MB read
  Socket errors: connect 0, read 0, write 0, timeout 858
Requests/sec:    584.99
Transfer/sec:      3.54MB

(All containers restarted)

### Single product endpoint

wrk -t2 -c10 -d30s --latency http://13.207.188.150/api/product/3
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    77.72ms   50.21ms 427.33ms   75.16%
    Req/Sec    67.93     27.12   140.00     59.57%
  Latency Distribution
     50%   49.49ms
     75%  126.55ms
     90%  138.20ms
     99%  212.84ms
  3950 requests in 30.02s, 3.28MB read
  Non-2xx or 3xx responses: 1
Requests/sec:    131.56
Transfer/sec:    111.75KB

  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    75.96ms   47.17ms 398.34ms   72.09%
    Req/Sec    69.13     26.22   130.00     60.69%
  Latency Distribution
     50%   49.49ms
     75%  124.55ms
     90%  136.85ms
     99%  174.82ms
  4034 requests in 30.03s, 3.35MB read
  Non-2xx or 3xx responses: 2
Requests/sec:    134.35
Transfer/sec:    114.10KB

  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    73.69ms   43.45ms 231.90ms   66.28%
    Req/Sec    69.34     27.26   150.00     57.58%
  Latency Distribution
     50%   47.81ms
     75%  125.78ms
     90%  137.64ms
     99%  159.62ms
  4079 requests in 30.02s, 3.38MB read
Requests/sec:    135.85
Transfer/sec:    115.42KB

wrk -t8 -c50 -d30s --latency http://13.207.188.150/api/product/3
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   243.47ms  213.89ms   1.76s    92.75%
    Req/Sec    32.08     18.89   100.00     59.04%
  Latency Distribution
     50%  213.99ms
     75%  222.99ms
     90%  434.37ms
     99%    1.31s
  6637 requests in 30.03s, 5.51MB read
  Socket errors: connect 0, read 0, write 0, timeout 1
Requests/sec:    221.04
Transfer/sec:    187.79KB

  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   115.09ms   42.28ms 341.45ms   74.75%
    Req/Sec    53.06     17.18   121.00     79.11%
  Latency Distribution
     50%  122.99ms
     75%  141.87ms
     90%  157.11ms
     99%  220.74ms
  12434 requests in 30.03s, 10.32MB read
Requests/sec:    414.03
Transfer/sec:    351.77KB

  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   113.60ms   40.66ms 224.48ms   70.97%
    Req/Sec    53.65     17.08   111.00     78.23%
  Latency Distribution
     50%  122.93ms
     75%  142.29ms
     90%  157.52ms
     99%  217.13ms
  12649 requests in 30.03s, 10.49MB read
Requests/sec:    421.14
Transfer/sec:    357.81KB

wrk -t8 -c100 -d30s --latency http://13.207.188.150/api/product/3
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   254.58ms  153.59ms   1.81s    77.87%
    Req/Sec    54.40     37.70   161.00     63.69%
  Latency Distribution
     50%  217.94ms
     75%  252.40ms
     90%  434.85ms
     99%  866.10ms
  11737 requests in 30.03s, 9.74MB read
Requests/sec:    390.79
Transfer/sec:    332.02KB

  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   173.94ms   57.58ms 303.07ms   78.22%
    Req/Sec    70.27     41.86   212.00     51.71%
  Latency Distribution
     50%  211.21ms
     75%  217.91ms
     90%  222.03ms
     99%  230.86ms
  16489 requests in 30.03s, 13.68MB read
Requests/sec:    549.07
Transfer/sec:    466.49KB

wrk -t8 -c200 -d30s --latency http://13.207.188.150/api/product/3
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   354.64ms  190.72ms   1.98s    91.08%
    Req/Sec    75.13     51.81   242.00     63.73%
  Latency Distribution
     50%  280.85ms
     75%  415.05ms
     90%  483.62ms
     99%    1.17s
  16332 requests in 30.03s, 13.55MB read
  Socket errors: connect 0, read 0, write 0, timeout 135
Requests/sec:    543.77
Transfer/sec:    461.99KB

  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   254.49ms   66.48ms 518.89ms   77.78%
    Req/Sec    96.20     58.86   280.00     61.74%
  Latency Distribution
     50%  227.98ms
     75%  265.50ms
     90%  369.42ms
     99%  433.85ms
  23413 requests in 30.04s, 19.43MB read
Requests/sec:    779.47
Transfer/sec:    662.25KB

wrk -t8 -c500 -d30s --latency http://13.207.188.150/api/product/3
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   769.17ms  255.35ms   1.97s    82.54%
    Req/Sec    84.21     62.66   410.00     65.96%
  Latency Distribution
     50%  665.97ms
     75%  801.56ms
     90%    1.12s
     99%    1.76s
  18816 requests in 30.04s, 15.61MB read
  Socket errors: connect 0, read 0, write 0, timeout 22
Requests/sec:    626.42
Transfer/sec:    532.21KB

  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   598.91ms  181.71ms   1.30s    73.13%
    Req/Sec   109.42     99.47   595.00     84.21%
  Latency Distribution
     50%  631.02ms
     75%  672.62ms
     90%  853.84ms
     99%    1.10s
  24312 requests in 30.05s, 20.17MB read
Requests/sec:    809.09
Transfer/sec:    687.41KB

wrk -t8 -c1000 -d30s --latency http://13.207.188.150/api/product/3
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.17s   321.98ms   2.00s    70.65%
    Req/Sec   108.76    109.96   830.00     86.55%
  Latency Distribution
     50%    1.15s
     75%    1.34s
     90%    1.56s
     99%    1.94s
  24414 requests in 30.05s, 20.26MB read
  Socket errors: connect 0, read 2041, write 0, timeout 308
  Non-2xx or 3xx responses: 2
Requests/sec:    812.34
Transfer/sec:    690.13KB

 Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.16s   290.79ms   2.00s    72.27%
    Req/Sec   115.47    115.55   740.00     88.13%
  Latency Distribution
     50%    1.17s
     75%    1.32s
     90%    1.53s
     99%    1.93s
  24632 requests in 30.06s, 20.44MB read
  Socket errors: connect 0, read 2177, write 0, timeout 49
Requests/sec:    819.51
Transfer/sec:    696.26KB

(Containers restarted, redis stopped)

---
## Benchmarking with Cache DISABLED

### All products endpoint

1st test:
wrk -t8 -c50 -d30s --latency http://13.207.188.150/api/product
Running 30s test @ http://13.207.188.150/api/product
    8 threads and 50 connections
    Thread Stats Avg Stdev Max +/- Stdev 
        Latency 751.10ms 221.93ms 1.98s 78.52%
        Req/Sec 9.53 6.35 50.00 76.43% 

    Latency Distribution 
        50% 684.63ms 
        75% 862.24ms 
        90% 965.08ms 
        99% 1.60s 
    1895 requests in 30.05s, 11.43MB read 
Non-2xx or 3xx responses: 1 
Requests/sec: 63.07 Transfer/sec: 389.40KB

2nd test:
wrk -t8 -c50 -d30s --latency http://13.207.188.150/api/product
Running 30s test @ http://13.207.188.150/api/product
  8 threads and 50 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   778.46ms  248.44ms   2.00s    74.10%
    Req/Sec     9.26      6.00    40.00     77.03%
  Latency Distribution
     50%  716.42ms
     75%  878.03ms
     90%    1.07s
     99%    1.92s
  1815 requests in 30.05s, 10.94MB read
  Socket errors: connect 0, read 0, write 0, timeout 18
  Non-2xx or 3xx responses: 1
Requests/sec:     60.40
Transfer/sec:    372.84KB

3rd test:
wrk -t8 -c50 -d30s --latency http://13.207.188.150/api/product
Running 30s test @ http://13.207.188.150/api/product
  8 threads and 50 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   751.23ms  256.65ms   2.00s    77.10%
    Req/Sec     9.57      6.17    40.00     75.84%
  Latency Distribution
     50%  680.30ms
     75%  863.47ms
     90%    1.02s
     99%    1.81s
  1897 requests in 30.04s, 11.44MB read
  Socket errors: connect 0, read 0, write 0, timeout 4
Requests/sec:     63.16
Transfer/sec:    390.05KB

4th test:
wrk -t8 -c50 -d30s --latency http://13.207.188.150/api/product
Running 30s test @ http://13.207.188.150/api/product
  8 threads and 50 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   744.28ms  240.76ms   1.98s    74.36%
    Req/Sec     9.47      6.04    50.00     77.64%
  Latency Distribution
     50%  684.16ms
     75%  865.68ms
     90%    1.04s
     99%    1.76s
  1895 requests in 30.03s, 11.43MB read
  Socket errors: connect 0, read 0, write 0, timeout 11
Requests/sec:     63.10
Transfer/sec:    389.67KB

5th test:
wrk -t8 -c50 -d30s --latency http://13.207.188.150/api/product
Running 30s test @ http://13.207.188.150/api/product
  8 threads and 50 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   791.35ms  249.86ms   1.98s    74.63%
    Req/Sec     9.15      5.82    40.00     70.53%
  Latency Distribution
     50%  724.48ms
     75%  885.12ms
     90%    1.09s
     99%    1.78s
  1785 requests in 30.04s, 10.77MB read
  Socket errors: connect 0, read 0, write 0, timeout 3
Requests/sec:     59.43
Transfer/sec:    367.01KB

---

I say that the tests are pretty consistent, and i also manually curled the endpoint while the test was running to ensure that the endpoint isn't returning something unexpected and is actually returning the expected data, and it did return all the products as expected. 

---
1st test:
wrk -t8 -c100 -d30s --latency http://13.207.188.150/api/product
Running 30s test @ http://13.207.188.150/api/product
  8 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.37s   299.91ms   2.00s    70.61%
    Req/Sec     9.94      7.45    50.00     76.21%
  Latency Distribution
     50%    1.37s
     75%    1.54s
     90%    1.76s
     99%    1.98s
  1800 requests in 30.04s, 10.86MB read
  Socket errors: connect 0, read 0, write 0, timeout 255
Requests/sec:     59.92
Transfer/sec:    370.05KB

2nd test:
wrk -t8 -c100 -d30s --latency http://13.207.188.150/api/product
Running 30s test @ http://13.207.188.150/api/product
  8 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.38s   368.84ms   2.00s    72.32%
    Req/Sec    10.12      8.91    70.00     79.37%
  Latency Distribution
     50%    1.45s
     75%    1.58s
     90%    1.79s
     99%    1.99s
  1728 requests in 30.04s, 10.42MB read
  Socket errors: connect 0, read 0, write 0, timeout 366
  Non-2xx or 3xx responses: 1
Requests/sec:     57.53
Transfer/sec:    355.09KB

3rd test:
wrk -t8 -c100 -d30s --latency http://13.207.188.150/api/product
Running 30s test @ http://13.207.188.150/api/product
  8 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.36s   340.86ms   2.00s    65.43%
    Req/Sec    10.06      7.40    70.00     79.04%
  Latency Distribution
     50%    1.35s
     75%    1.59s
     90%    1.78s
     99%    1.99s
  1889 requests in 30.03s, 11.39MB read
  Socket errors: connect 0, read 0, write 0, timeout 214
Requests/sec:     62.90
Transfer/sec:    388.46KB

---

I think that the pattern is pretty clear that with no thread pooling there are no panics and rust errors like earlier. The logs of api container only contains warnings of redis set/get failures like i have in the code. 

example warnings:
```
WARNING:  Redis set failed for products:all:page:1:limit:20: Error -3 connecting to redis:6379. Temporary failure in name resolution.
INFO:     Cache miss - fetching page 1 from DB
INFO:     Cache miss - fetching page 1 from DB
WARNING:  Redis set failed for products:all:page:1:limit:20: Error -3 connecting to redis:6379. Temporary failure in name resolution.
WARNING:  Redis set failed for products:all:page:1:limit:20: Error -3 connecting to redis:6379. Temporary failure in name resolution.
INFO:     Cache miss - fetching page 1 from DB
WARNING:  Redis set failed for products:all:page:1:limit:20: Error -3 connecting to redis:6379. Temporary failure in name resolution.
WARNING:  Redis set failed for products:all:page:1:limit:20: Error -3 connecting to redis:6379. Temporary failure in name resolution.
WARNING:  Redis set failed for products:all:page:1:limit:20: Error -3 connecting to redis:6379. Temporary failure in name resolution.
WARNING:  Redis set failed for products:all:page:1:limit:20: Error -3 connecting to redis:6379. Temporary failure in name resolution.
WARNING:  Redis set failed for products:all:page:1:limit:20: Error -3 connecting to redis:6379. Temporary failure in name resolution.
WARNING:  Redis get failed for products:all:page:1:limit:20: Error -3 connecting to redis:6379. Temporary failure in name resolution.
WARNING:  Redis set failed for products:all:page:1:limit:20: Error -3 connecting to redis:6379. Temporary failure in name resolution.
WARNING:  Redis set failed for products:all:page:1:limit:20: Error -3 connecting to redis:6379. Temporary failure in name resolution.
WARNING:  Redis set failed for products:all:page:1:limit:20: Error -3 connecting to redis:6379. Temporary failure in name resolution.
WARNING:  Redis set failed for products:all:page:1:limit:20: Error -3 connecting to redis:6379. Temporary failure in name resolution.
WARNING:  Redis set failed for products:all:page:1:limit:20: Error -3 connecting to redis:6379. Temporary failure in name resolution.
```
