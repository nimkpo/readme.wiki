# 排查手段
* 1. JVM crash的日志hs_err_、
* 2. coredump日志，
* 3. 同时寻找 /var/log/message中出错的信息并没有发现有用的价值
* 4. 开启coredump 使用gdb 查看coredump文件。发现申请内存失败，内存操作crash等信息 具体命令 gdb nginx coredump文件
* 5. 查看/var/log/dmseg 包含内核缓存信息，命令dmseg | tail 查看最近记录。发现java进程被杀死信息
[26922518.559129] Killed process 16294, UID 574, (java) total-vm:6013912kB, anon-rss:5131020kB, file-rss:2216kB


```
主动call lua gc

function check_gc(threshold, delta)
    if not threshold then
        threshold = 4096 -- 64MB65536-> 4M
    end
    if not delta then
        delta = 300      -- 5min
    end
    if not package.loaded.force_gc_last then
        package.loaded.force_gc_last = ngx.time()
    end
     local t = ngx.time()
     local gclast = package.loaded.force_gc_last 
     if (t - gclast) >= delta then
         local cmem = collectgarbage("count")
         package.loaded.force_gc_last = t
        -- ngx.log(ngx.ERR, string.format("gc Worker info pid=%d: GC %.3fKb last:%d",ngx.var.pid,  cmem, gclast))
        if  cmem >= threshold then
            collectgarbage()
            local nmem = collectgarbage("count")
            ngx.log(ngx.ERR, string.format("gc Worker call pid=%d: GC %.3fKb -> %.3fKB (delta=%ds)",
                     ngx.var.pid,cmem, nmem, t - gclast))
        end
     end
end

```