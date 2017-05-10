# 排查手段
* 1.JVM crash的日志hs_err_、
* 2. coredump日志，
* 3.同时寻找 /var/log/message中出错的信息并没有发现有用的价值
* 4. 开启coredump 使用gdb 查看coredump文件。发现申请内存失败，内存操作crash等信息 具体命令 gdb nginx coredump文件
* 5. 查看/var/log/dmseg 包含内核缓存信息，命令dmseg | tail 查看最近记录。发现java进程被杀死信息
[26922518.559129] Killed process 16294, UID 574, (java) total-vm:6013912kB, anon-rss:5131020kB, file-rss:2216kB