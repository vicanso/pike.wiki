一直以来都使用`varnish`来做HTTP缓存，喜欢它的性能高效与vcl配置的强大。在规范化缓存的配置之后，强大的vcl对于我也没有太多的作用了，此时我更希望易上手，更简洁的配置，`Pike`则由此诞生。

## 特性

- 基于yaml的配置，简洁易懂
- WEB管理后台，提供直观的backend监控、系统性能以及缓存清理功能
- 标准化的基于HTTP头Cache-Control缓存控制
- 缓存数据预压缩（gzip与br），避免每次响应时重新压缩（如果客户端不支持压缩则解压），减少带宽占用
- 自定义日志格式，支持二十多种placeholder，如：cookie，请求头字段，响应头字段，响应时间等。
- 支持自定义HTTP响应头配置
- 支持多种形式的backend选择算法，可满足`session sticky`的应用场景

## 配置

```yaml
# HTTP response header 中的 Pike 
name: Pike
# 程序监听的端口，默认为 :3015
listen: :3015
# 数据缓存的db文件（必须指定）
db: /tmp/pike.cache
# 后台管理员页面路径，如果不配置，无法使用管理员功能
adminPath: /pike
# 管理员验证token
adminToken: ry3WwvhVG

directors:
  -
    # 名称
    name: tiny 
    # backend的健康检测，如果不配置，则默认判断该端口是否被监听
    ping: /ping
    # prefix与host是AND的关系 （两者都为可选配置）
    # 判断请求url的是否包含该前缀，如果是，则是此director
    # prefixs:
    #   - /api
    # rewrites:
    #   - "/api/*:/$1"
    # hosts:
    #   - aslant.site 
    # backend列表
    backends:
      - http://127.0.0.1:5018
```

配置好之后，则执行如下命令启动docker:

```bash
docker run -d \
  -p 3015:3015 \
  -v ~/tmp/config.yml:/etc/pike/config.yml \
  vicanso/pike
```

启动完成之后，根据配置的管理路径，在浏览器中打开`http://127.0.0.1:3015/pike/index.html`，则可查看应用的相关状态，至此`Pike`已成功启动。

## 性能

虽然说现在各类集群服务的盛行，大部分性能问题都可通过扩展来解决，但软件的性能还是决定软件是否可用的主要标准。

### 客户端不支持压缩

由于默认缓存的数据只有gzip与br两份数据（现在的客户端都支持两种压缩之一），因此如果客户端不支持，需要将gzip解压返回，性能有所损耗，平均每个请求的数据量为：24KB。

```bash
wrk -t10 -c2000 -d1m 'http://127.0.0.1:3015/api/i18ns' --latency --timeout 3s

Running 1m test @ http://127.0.0.1:3015/api/i18ns
  10 threads and 2000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   373.53ms  460.48ms   3.00s    85.21%
    Req/Sec   832.91    209.89     2.04k    71.07%
  Latency Distribution
     50%  246.35ms
     75%  603.95ms
     90%    1.01s
     99%    1.94s
  497138 requests in 1.00m, 11.14GB read
Requests/sec:   8273.95
Transfer/sec:    189.79MB
```

### 客户端支持gzip压缩

缓存数据中有gzip与br数据，因此无需要重新做压缩，性能较高，平均每个请求的数据量为：5KB。

```bash
wrk -H 'Accept-Encoding: gzip, deflate' -t10 -c2000 \
-d1m 'http://127.0.0.1:3015/api/i18ns' --latency --timeout 3s

Running 1m test @ http://127.0.0.1:3015/api/i18ns
  10 threads and 2000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   203.61ms  226.35ms   3.00s    85.52%
    Req/Sec     1.31k   240.96     3.15k    74.11%
  Latency Distribution
     50%  157.26ms
     75%  315.03ms
     90%  506.21ms
     99%  963.79ms
  785711 requests in 1.00m, 4.13GB read
Requests/sec:  13075.99
Transfer/sec:     70.40MB
```

### 客户端支持br压缩

缓存数据中有gzip与br数据，因此无需要重新做压缩，性能较高，平均每个请求的数据量为：4KB。

```bash
wrk -H 'Accept-Encoding: br, gzip, deflate' -t10 -c2000 \
-d1m 'http://127.0.0.1:3015/api/i18ns' --latency --timeout 3s

Running 1m test @ http://127.0.0.1:3015/api/i18ns
  10 threads and 2000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   199.74ms  222.63ms   2.30s    85.41%
    Req/Sec     1.33k   292.32     3.47k    79.24%
  Latency Distribution
     50%  154.28ms
     75%  309.51ms
     90%  498.98ms
     99%  946.04ms
  795014 requests in 1.00m, 3.58GB read
Requests/sec:  13230.77
Transfer/sec:     61.09MB
```

上面的测试中，`pike`是以docker的形式运行，`docker-proxy`会占用了部分的CPU资源，下面再测试非docker下的性能测试（只测试gzip）:

```bash
wrk -H 'Accept-Encoding: gzip, deflate' -t10 -c2000 \
-d1m 'http://127.0.0.1:3015/api/i18ns' --latency --timeout 3s

Running 1m test @ http://127.0.0.1:3015/api/i18ns
  10 threads and 2000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   212.12ms  277.83ms   2.99s    86.40%
    Req/Sec     1.71k   441.18     4.68k    70.75%
  Latency Distribution
     50%  130.96ms
     75%  330.50ms
     90%  569.07ms
     99%    1.19s
  1018914 requests in 1.00m, 5.36GB read
Requests/sec:  16965.24
Transfer/sec:     91.34MB
```


`Pike`在性能已超过10k/rps，对于大部分的网站已经能满足性能上的需求，如果对于性能有更高要求的可以不使用docker的形式执行，或者直接使用`varnish`。`Pike`性能虽然比不上`varnish`，但它的配置更简单，而且也有直观的管理后台功能。

## 流程图

![](https://github.com/vicanso/pike/blob/master/process.png)

最后，如果有兴趣试用，可以在`github`上向我反馈。在此，感恩不言谢！

