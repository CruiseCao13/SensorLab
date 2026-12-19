# SensorLab

**一台电脑，分别扮演传感器和读取它的主控。** 在终端里看原始字节、读数和校验结果。第一次运行无需接线。

[快速体验](#快速体验) · [故障注入](#故障注入) · [双端通信](#双端通信) · [实物测试](USAGE.zh.md) · [完整源码与测试包](SensorLab-0.3.zip)

![SensorLab 六个模拟传感器的原始字节和解码结果](bench.png)

## 快速体验

在 GitHub 点 **Code → Download ZIP**，解压后进入包含 `sensorlab.py` 的文件夹。也可以只下载 [sensorlab.py](sensorlab.py) 和 [cli.txt](cli.txt)。推荐 Python 3.12，已在 Linux x86-64 验证。

```bash
python -m pip install -r cli.txt
python sensorlab.py demo
python sensorlab.py demo --fault
```

如果系统只提供 python3，请将命令里的 python 换成 python3。Linux 提示系统环境受管理时，先运行 `python3 -m venv .venv` 和 `source .venv/bin/activate`。Windows 上可用 py 试离线演示，尚未实测 Windows。

## 故障注入

正常时 MH-Z19 返回 **620 ppm**。把回应帧末尾的校验字节从 `CB` 改成 `CA`，浓度字段仍是 620，程序会丢弃这一帧。看到 **5/6** 和 **DROP** 就是预期结果。

![模拟 MH-Z19 校验失败的终端输出](fault.png)

## 双端通信

Linux 下打开两个终端。先在 A 运行模拟器。

```bash
python sensorlab.py target MH-Z19 --value 822
```

把 A 打印的端口复制到 B，替换下面的示例端口。

```bash
python sensorlab.py read MH-Z19 --port /dev/pts/3
```

B 主动发出 9 字节查询，A 回复浓度，B 再验证校验和。改成 1200 重试，可以看出帧里哪些字节跟着变了。按 Ctrl+C 停止模拟端。

## 目前支持什么

| 接口 | 型号 | 已验证范围 |
|---|---|---|
| I²C | SHT31、SHT40、BH1750、TMP102 | 帧模拟，TMP102 支持跨进程事务 |
| SPI | MAX6675 | 帧模拟、断偶检查、跨进程事务 |
| UART | MH-Z19 | 9600 8N1 查询与响应，Linux 伪串口双向测试 |
| 1-Wire | DS18B20 | 完整源码包中的独立 C 实验，含 12 位转换与 CRC |

**硬件接口处于实验阶段。** `python sensorlab.py ports` 只列出本机可见端口。实物测试须指定型号和端口，并使用匹配的适配器。USB 转串口无法直接代替 I²C 或 SPI 从机。PASS 只表示帧通过当前解析规则，不能证明测量准确或设备完好。

[实物接线和命令](USAGE.zh.md) · [下载完整实验包](SensorLab-0.3.zip)

完整包包含模块化源码、测试、24 份 ESPHome 配置、资料索引、通用 RV32 实验，以及待实板验证的 ESP32-S3 桥接草稿。24 份配置不是 24 个仿真模型。ESPHome 固件尚未在这个模拟器上运行。

## 参与测试

欢迎在 [Issues](https://github.com/CruiseCao13/SensorLab/issues) 反馈。请写清系统、Python 版本、模拟或实物、型号、适配器、执行命令、预期和实际输出。请隐去序列号、用户名和个人路径。
