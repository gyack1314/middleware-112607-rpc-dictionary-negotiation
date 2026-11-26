# RPC 压缩字典协商与解码资源管理

frame 字节为合成的 ASCII 网络片，原始载荷大小与实际传输大小分别给出。dict 的 memory 为实际占用解码内存。epoch 代表运输接入代次。每次发送尝试含 attempt。

## 输入消息

每个 JSONL 文件是一段独立输入记录。每行包括整数秒点 at、消息名称 kind 与对象 record。at 代表中间件收到消息的时刻，同一秒内按行序提交。业务时间和对应回执引用写在 record 中。

- **link**　name/epoch/direction 与 window/memory/codecs。
- **dict**　id/memory/digest，合成校验标签。
- **installed**　name/epoch/direction/dict/digest 证实字典可用。
- **msg**　id/link/direction/raw_bytes，限定原始解码大小。
- **start**　id/attempt/epoch/codec/dict，实际选用的编码。 wire_bytes 是本次编码消息的总字节数。
- **frame**　attempt/start/end/text。
- **seen**　attempt/through，表示收到编码前缀。
- **decoded**　attempt/outcome，ok 表示已经解码交付，isolated 表示旧尝试已隔离且无交付。
- **resume**　link/epoch/attempt/has_context。
- **evict**　link/direction/dict 尝试卸载。
- **uninstalled**　link/epoch/direction/dict 确证卸载。
- **inspect**　查询 link 或 id。
- **restart**　代理重启。

## 示例

- cannot-evict-open-message-dictionary.jsonl
- lost-context-needs-a-new-attempt.jsonl

## 读取演练资料

运行环境为 Python 3.11，只使用标准库。在根目录运行以下命令可核对文件格式及读取接口。

    python3 scenario_reader.py examples
    python3 -m unittest discover -v

资料读取器会按文件统计各类参与方消息的数量。演练记录只描述各参与方交给系统的输入。
