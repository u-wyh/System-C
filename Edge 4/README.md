# Edge 4 · TCP Echo 与 Nginx 转发实验

这个阶段用同一个压测客户端比较直连与通过 Nginx 转发的 TCP 服务。日志和压测输出由各自的运行命令生成。

## 本地回环演示

需要 Linux、支持 C++17 的 g++ 和 nlohmann/json 头文件。在当前目录构建服务端和客户端：

```sh
g++ -O2 -std=c++17 -pthread server.cpp -o server
g++ -O2 -std=c++17 -pthread client.cpp -o client
./server --no-watchdog config.json --port 8080 --log-file server-direct.log
```

另开终端，启动两个连接，每个连接发五条消息：

```sh
./client 127.0.0.1 8080 2 5 2
```

查看客户端的发送与接收统计，再通过 Ctrl+C 停止服务端。转发实验使用 [nginx-stream.conf](nginx-stream.conf)，相关运行记录见 [record.txt](record.txt)。
