基本定位问题如下：
ERR_SPDY_PROTOCOL_ERROR

* 1.chrome新58版本的在安全修复中把TLS的配置做了订正，非标准的header不可以再使用。老版本无这个问题（这个需要明天看下google的文档再次确认。）
* 2.tengine配置中ngx.header["Server-Name"] = ngx.var.hostname..":"..ngx.var.server_addr; 中http头部记录后端处理的Server以示区别。
* 3.但由于使用的是Server Name这种非标准的header导致已经升级58版本的chrome不可访问，其他无更新的浏览器也无此问题。所以用-将Server-name串联。修复bug


