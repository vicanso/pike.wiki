`Pike`使用尽可能简单的配置方式，也可以自行调整配置参数，在此一一讲解各参数的用途与建议配置方式：

## listen

```yaml
listen: :3015
```

程序监听端口，默认为":3015"，表示监听该服务器下所有IP的3015端口，等同于"0.0.0.0:3015"。如果只需要指定IP，可以根据需要调整，如"127.0.0.1:3015"。

## db

```yaml
db: /tmp/pike.cache
```

数据缓存的DB文件路径，此参数必须指定，为了更好的已开通建议选择SSD的目录。缓存的处理使用[pogreb](https://github.com/akrylysov/pogreb)。

## adminPath

```yaml
adminPath: /pike
```

后台管理页面路径，如果不配置此参数，则无法使用后台管理功能（如缓存清理等），建议配置。如示例所示，如果配置为`/pike`，则管理后台可以在浏览器中输入`http://127.0.0.1:3015/pike`，则可进入管理后台。

## adminToken

```yaml
adminToken: ry3WwvhVG
```

后台管理认证token，此参数配置用于验证后台管理相关功能的权限。因此在配置使用后台管理功能必须添加此token，尽可能复杂（token在验证后会保存在浏览器localstorage），而且只在自己的机器上操作。

## identity

```yaml
identity: host method path proto scheme uri userAgent query ~jt >X-Token ?id
```

定义生成HTTP请求缓存key的配置，默认为`host method uri`，建议使用默认配置（注意前提为只有GET HEAD的请求才可缓存）。示例的配置规则如下：

- `host` HTTP的请求Host
- `method` HTTP的请求Method
- `path` HTTP的请求Paht
- `proto` HTTP的请求Proto，为`HTTP/1.0` `HTTP/1.1`等
- `schema` HTTP请求的Schema，为`https`或`http`
- `uri` HTTP请求的URI，包括querystring
- `userAgent` HTTP请求的UserAgent
- `query` HTTP请求的querystring
- `~jt` 表示取cookie jt的值，~开头表示从HTTP请求的cookie中取值，后面表示该cookie的key
- `>X-Token` 表示取HTTP请求头的`X-Token`的值，>表示从HTTP请求头中取值，后面表示该请求头的key
- `?id` 表示从querystring中取id的值，?表示从querystring中取值，后面表示该query的key


## etag

```yaml
etag: true
```

配置是否生成ETag，黑认为`false`。如果设置为`true`，则对于`backend`返回的响应，如果没有ETag则根据响应内容生成`ETag`。在此需要注意的是，因为生成ETag需要对损耗一部分CPU资源，如果接口数据经常变化的，则不建议配置此参数。但是如果数据不常变化，配置ETag则可更好的利用`304`以达到提升响应速度，减少带宽使用。

## enableServerTiming

```yaml
enableServerTiming: false
```

是否启用Server-Timing，启用之后会将`Pike`中每个middleware的处理时间以Server-Timing的形式返回，此功能可根据需要启用（启用对性能没有太大的影响）。

### compressMinLength

```yaml
compressMinLength: 1024
```

配置压缩数据的最小长度，设置为0或者不设置则使用默认值(1024)，对于外网应用，设置为1KB算是比较合理的（更小的尺寸压缩后有可能体积反而增大）。而如果是内网应用，网络带宽没有瓶颈，则可以调整为更大的值，避免压缩数据的CPU损耗。如果希望对所有数据都做压缩处理，可配置为负数，不建议使用此配置方式。

### compressLevel

```yaml
compressLevel: 0
```

设置数据的压缩级别，默认为`0`，如果使用默认值，对于`gzip`则使用`gzip.DefaultCompression`定义的级别，而`br`则使用`9`。如果需要更高的压缩级别则可以自己选择调整，没有特别场景则使用默认值则可。

### concurrency

```yaml
concurrency: 0
```

程序并发限制，如果不设置或设置小于等于0则使用默认值 (256 * 1024)，可以根据实际需求调整限制的并发数。

### connectTimeout

```yaml
connectTimeout: 10s 
```

设置与backend的连接超时间隔，默认为10秒，默认值已经算是一个比较长的时间，对于绝大部分应用已能满足，建议可根据当前应用的响应时间选择较合理的值。

### expiredClearInterval

```yaml
expiredClearInterval: 300s
```

设置缓存清理间隔时间，默认值为300s。如果设置太短的间隔时间，会导致在清理缓存锁得太频繁，影响性能，我在应用过程中300s算是一个比较正常的值，不会导致过多的占用空间，也不会过多的影响性能，如果内存较多空闲，可以选择更长的清理时间。


### logFormat

```yaml
logFormat: "pike\t{when-iso-ms} - {client-ip} - \"{method} {uri}\" {status} {size} {latency-ms}ms"
```

日志格式化配置，支持多种placeholder设置，通过`{}`指定placheholder，如下：

- `host` HTTP请求的Host
- `method` HTTP请求的Method
- `path` HTTP请求的Path
- `proto` HTTP请求的Proto
- `query` HTTP请求的querystring
- `remote` HTTP请求的RemoteAddr
- `clientIP` HTTP请求的客户IP（按照`X-Forwarded-For`-->`X-Real-IP`-->`RemoteAddr`获取）
- `schema` HTTP请求的Schema，`https`或`http`
- `uri` HTTP请求的URI
- `~cookie` HTTP请求的cookie，以`~`开头表示从Cookie中取值，后面则是要取的Cookie名称
- `>Header` HTTP请求的Header，以`>`开头表示从请求头中取值，后面则是请求头的名称
- `<Header` HTTP响应的Header，以`<`开头表示从响应头中聚会，后面则是响应头的名称
- `referer` HTTP请求的referer
- `userAgent` HTTP请求的userAgent
- `when` HTTP请求响应的时间，以`RFC3339`格式化
- `whenISOMs` HTTP请求响应的时间，以`2006-01-02T15:04:05.999Z07:00`格式化
- `whenUnix` HTTP请求响应时间，返回Unix时间戳(单位秒)
- `status` HTTP请求响应状态码
- `size` HTTP请求响应数据长度（单位字节）
- `sizeHuman` HTTP请求响应数据长度（自动转化为KB MB等单位展示，更直观）
- `latency` HTTP请求处理耗时（根据时间自动转换单位，更直观）
- `latencyMs` HTTP请求耗时（单位ms）

### accessLog

```yaml
accessLog: console
```

accessLog支持四种配置形式：

- `console` 日志输出至标准输出
- `文件形式` /tmp/pike/access.log，日志以追加的形式写入文件
- `UDP` udp://192.168.1.8:7349，UDP日志形式
- `目录形式` /tmp/pike，目录形式需要与`logType`匹配使用，按日分割在目录中写入日志文件

### logType

```yaml
logType: date
```

日志类型，可以配置为`date`则日志按天分割，要注意此时需要将`accessLog`配置为目录。

### textTypes

```yaml
textTypes:
  - text
  - javascript
  - json
```

配置文本类型（Content-Type包含此类型字符串会被压缩），默认上述三种配置，可以根据项目需求增加文本类型。

### header

```yaml
header:
  - "X-Server:${SERVER}"
  - "X-Location:GZ"
```

需要全局添加的HTTP响应头，如果是${name}的形式则表示从ENV中获取`name`的值，可根据需求添加一些全局公共的响应头。

### requestHeader

```yaml
requestHeader:
  - "X-Server:${SERVER}"
  - "X-Location:GZ"
```

与`header`的配置类似，只是用于添加至请求头。

### rewrites

```yaml
rewrites:
  - "/old:/new"
  - "/api/*:/$1"
  - "/js/*:/public/javascripts/$1"
  - "/users/*/orders/*:/user/$1/order/$2"
```

需要做rewrite的url规则，用于在请求转发至`backend`的时候将url重写。前半部分表示源url匹配的规则，后半部分则表示重写后的规则。源url规则中的`*`对应重写规则中的`$x`(x表示第几个，从1开始)。

### directors

```yaml
directors:
  -
    # 名称
    name: tiny 
    # backend的选择策略，支持 random roundRobin ipHash uriHash first header:field  cookie:name
    # 默认为 roundRobin
    policy: "cookie:jt"
    # backend的健康检测，如果不配置，则默认判断该端口是否被监听
    ping: /ping
    # prefix与host是AND的关系
    # 判断请求url的是否包含该前缀，如果是，则是此director
    prefixs:
      - /api
    rewrites:
      - "/api/*:/$1"
    # 判断请求的host是否符合，如果符合，则是此director
    hosts:
      - aslant.site 
    # 请求头，单独设置至此director（和全局header的配置方式一样）
    requestHeader:
      - "X-Version:${VERSION}" 
    header:
    # 响应头，单独设置至此director（和全局header的配置方式一样）
      - "X-Powered-By:koa"
    # backend列表
    backends:
      - http://127.0.0.1:5018
      - http://192.168.31.3:3001
      - http://192.168.31.3:3002
```

director的配置，每个director对应匹配规则以及相应的backend列表，可以配置多个director。

#### director.name

director的名字，用于在管理后台中显示。

#### director.policy

director中backend的选择策略，支持`random`, `roundRobin`, `ipHash`, `uriHash`, `first`, `header:field`, `cookie:name`的策略形式，默认为`roundRobin`。其中`header`的`field`表示以请求头中的`field`对应的值来选择`backend`，`cookie`也是同样的处理。

#### director.ping

配置backend的健康检测url，如果没有配置则直接检测backend配置的端口是否被监听，建议配置此参数（注意该请求的响应状态码必须>=200 && < 400才认为该backend可用）。

#### direcotr.prefixs

配置该director的请求前缀列表，如果有配置此参数，则只有请求的url前缀符合此列表的才由该director处理。

#### director.hosts

配置该director的请求host列表，如果有配置此参数，则请求url的host符合此列表才由该director处理（prefixs与hosts是AND的匹配关系）。

#### director.rewrites

此配置与`rewrites`，只是它仅用于此director。

#### director.requestHeader

此配置与`requestHeader`，只是它仅用于此director。

#### director.header

此配置与`header`，只是它仅用于此director。

#### director.backends

director对应的backend列表，符合的请求按照配置的policy转发至可用的backend。

