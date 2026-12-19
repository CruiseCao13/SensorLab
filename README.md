# SensorLab

调传感器时，最费时间的往往是这一步：屏幕上没读数，到底是传感器没回，还是自己的程序没读懂？

我做了一个小工具，把收到的字节和解出来的数值放在同一行。手边没有传感器，也能在电脑上开两个终端，一个模拟传感器，另一个发命令读它。

**想请你帮我试一下 0.3 版。** 我在 Linux 上跑过了，现在最想知道两件事：换一台电脑能不能顺利启动？接上你手里的传感器，读出来的数和你平时用的程序对不对得上？

[下载项目 ZIP](https://github.com/CruiseCao13/SensorLab/archive/refs/heads/main.zip) · [反馈测试结果](https://github.com/CruiseCao13/SensorLab/issues/new?title=%5B%E8%AF%95%E7%94%A8%5D%20%E7%B3%BB%E7%BB%9F%20%2F%20%E6%B5%8B%E8%AF%95%E9%A1%B9&body=%E7%B3%BB%E7%BB%9F%E4%B8%8E%20Python%20%E7%89%88%E6%9C%AC%EF%BC%9A%0A%E6%B5%8B%E8%AF%95%E9%A1%B9%E6%88%96%E4%BC%A0%E6%84%9F%E5%99%A8%E5%9E%8B%E5%8F%B7%EF%BC%9A%0A%E8%BF%90%E8%A1%8C%E7%9A%84%E5%91%BD%E4%BB%A4%EF%BC%9A%0A%E5%AE%9E%E9%99%85%E7%9C%8B%E5%88%B0%E7%9A%84%E7%BB%93%E6%9E%9C%EF%BC%9A%0A%E5%8E%9F%E6%9C%AC%E6%9C%9F%E5%BE%85%E4%BB%80%E4%B9%88%EF%BC%88%E5%8F%AF%E9%80%89%EF%BC%89%EF%BC%9A%0A%E9%80%82%E9%85%8D%E5%99%A8%E3%80%81%E5%9C%B0%E5%9D%80%E6%88%96%E6%B3%A2%E7%89%B9%E7%8E%87%EF%BC%88%E6%9C%89%E7%A1%AC%E4%BB%B6%E5%86%8D%E5%A1%AB%EF%BC%89%EF%BC%9A%0A%0A%E5%8F%AF%E9%99%84%E6%88%AA%E5%9B%BE%E6%88%96%E5%8E%9F%E5%A7%8B%E5%B8%A7%EF%BC%8C%E8%AF%B7%E5%85%88%E9%81%AE%E4%BD%8F%E7%94%A8%E6%88%B7%E5%90%8D%E3%80%81%E8%B7%AF%E5%BE%84%E5%92%8C%E8%AE%BE%E5%A4%87%E5%BA%8F%E5%88%97%E5%8F%B7%E3%80%82) · [接线与硬件指南](USAGE.zh.md)

![终端里并排显示传感器型号、总线、原始字节、读数和帧检查结果](bench.png)

## 挑一项试试就好

| 你手边有什么 | 最想请你帮忙看的地方 |
| --- | --- |
| 一台电脑 | [第一次运行](#第一次运行)能否看到六行读数？窗口缩窄后，表格还能看清吗？ |
| Linux，手边没板子 | [开两个终端](#开两个终端)，把 822 改成 1200，读数会跟着变吗？ |
| 传感器和适配器 | [接真传感器](#接真传感器)，连续读三次，有超时、跳值或单位错误吗？ |
| ESP32 和 USB 转 TTL 串口 | [让电脑模拟传感器](#让电脑模拟传感器)，看看你的主控能不能收到 620 ppm。 |

## 第一次运行

解压下载的文件，打开有 `sensorlab.py` 和 `cli.txt` 的那一层文件夹，在这里打开终端。**不用再解压里面的 SensorLab-0.3.zip**，那份是给想看模块源码、C 语言实验和测试的人准备的。

我用的是 Python 3.12。下面的命令只读模拟数据，不会打开硬件端口。

**Linux / macOS**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r cli.txt
python sensorlab.py demo
python sensorlab.py demo --fault
```

**Windows PowerShell**（欢迎帮忙试跑，尚未在 Windows 验证）

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r cli.txt
.\.venv\Scripts\python.exe sensorlab.py demo
.\.venv\Scripts\python.exe sensorlab.py demo --fault
```

**第一次看 6/6，第二次看 5/6。** 两次都符合，基础演示就跑通了。终端较窄时会自动收起原始字节列，拉宽窗口后重新运行即可。

### 为什么第二次少了一条？

看图里最后一行。MH-Z19 的浓度字段仍然是 `02 6C`，换算后是 620 ppm。我故意把末尾的校验字节从 `CB` 改成了 `CA`。程序应该显示 **DROP**，丢掉这条读数。要是它还显示 PASS，请把截图发给我。

![故障演示，MH-Z19 的校验字节被改成 CA，程序预期 CB 并拒收该帧](fault.png)

<details>
<summary>没跑起来？先看这里</summary>

- 找不到 `cli.txt` 或 `sensorlab.py`：确认终端所在目录。Windows 用 `dir`，Linux 和 macOS 用 `ls`。
- 提示缺少 `rich` 或 `serial`：用安装依赖时的同一个 Python 运行程序。新开终端后要重新激活虚拟环境。
- `ports` 没有列出设备：这不影响 demo。插拔适配器，比较两次端口列表，确认系统有没有识别到它。
- 出现 **CHECK**：保留这一行的错误信息。端口占用、权限不足、读超时都会触发它，单凭这行还判断不了传感器好坏。

</details>

## 开两个终端

这个实验用 Linux 伪串口。两个终端都进入项目目录并执行 `source .venv/bin/activate`。

**终端 A** 模拟一颗 MH-Z19，先让它报告 822 ppm。

```bash
python sensorlab.py target MH-Z19 --value 822
```

看到 `READY` 后让它继续运行。**终端 B** 发起查询，把下面的 `/dev/pts/3` 换成 A 实际打印的端口。

```bash
python sensorlab.py read MH-Z19 --port /dev/pts/3
```

在 A 按 Ctrl+C，把 822 换成 1200 再启动。端口可能会变，记得在 B 里一起更新。下面是我实际收到的两帧。

| A 设置的值 | B 收到的字节 |
| --- | --- |
| 822 ppm | `FF 86 03 36 41 00 00 00 00` |
| 1200 ppm | `FF 86 04 B0 41 00 00 00 85` |

第 3、4 个字节是浓度，最后一个是校验和。若第二次仍读到旧值，请把两个窗口一起截下来。

## 接真传感器

**实物部分还缺上板验证。** 目前能从电脑发起读取的有下面六种型号。已装好驱动的 Linux 用户可以先运行 `python sensorlab.py ports`。它列出适配器，不会自动识别传感器。

| 接口 | 型号与默认设置 |
| --- | --- |
| I²C | SHT31 或 SHT40（均为 0x44，请分开接）、TMP102（0x48）、BH1750（0x23） |
| SPI | MAX6675，模式 0，250 kHz |
| UART | MH-Z19，9600 8N1，只查询 CO₂ 浓度 |

先核对型号、电平、接线和系统设备号。**只选对应的一行**，把端口换成你自己的。普通 USB 转串口不能直接读 I²C 或 SPI。

```bash
python sensorlab.py read SHT31 --port /dev/i2c-1 --count 3
python sensorlab.py read MAX6675 --port /dev/spidev0.0 --count 3
python sensorlab.py read MH-Z19 --port /dev/ttyUSB0 --count 3
```

最有用的反馈是**同一颗传感器的对照读数**。比如你平时用 ESPHome 读温湿度，可以在环境稳定时记下它的读数，再换 SensorLab 读三次。请勿让两套程序同时占用接口。PASS 只说明数据帧通过了当前检查，测量准不准还要看对照。

## 让电脑模拟传感器

如果你有一块正在开发的 ESP32，可以把它当主控，用电脑代替 MH-Z19 回答查询。先看[串口接线说明](USAGE.zh.md)，确认电平兼容、收发交叉、两端共地。

```bash
python sensorlab.py serve MH-Z19 --port /dev/ttyUSB0 --ppm 620
```

电脑会等待主控发送 `FF 01 86 00 00 00 00 00 79`，收到后才回复。想请你确认主控能否读到 **620 ppm**。如果只能读到一次，或一直超时，请附上主控型号、驱动版本和串口日志。

I²C 和 SPI 的实体从机需要额外的桥接硬件。完整包里的 ESP32-S3 桥接固件还没编译上板，建议先从 UART 试起。

## 把结果发给我

[打开测试反馈单](https://github.com/CruiseCao13/SensorLab/issues/new?title=%5B%E8%AF%95%E7%94%A8%5D%20%E7%B3%BB%E7%BB%9F%20%2F%20%E6%B5%8B%E8%AF%95%E9%A1%B9&body=%E7%B3%BB%E7%BB%9F%E4%B8%8E%20Python%20%E7%89%88%E6%9C%AC%EF%BC%9A%0A%E6%B5%8B%E8%AF%95%E9%A1%B9%E6%88%96%E4%BC%A0%E6%84%9F%E5%99%A8%E5%9E%8B%E5%8F%B7%EF%BC%9A%0A%E8%BF%90%E8%A1%8C%E7%9A%84%E5%91%BD%E4%BB%A4%EF%BC%9A%0A%E5%AE%9E%E9%99%85%E7%9C%8B%E5%88%B0%E7%9A%84%E7%BB%93%E6%9E%9C%EF%BC%9A%0A%E5%8E%9F%E6%9C%AC%E6%9C%9F%E5%BE%85%E4%BB%80%E4%B9%88%EF%BC%88%E5%8F%AF%E9%80%89%EF%BC%89%EF%BC%9A%0A%E9%80%82%E9%85%8D%E5%99%A8%E3%80%81%E5%9C%B0%E5%9D%80%E6%88%96%E6%B3%A2%E7%89%B9%E7%8E%87%EF%BC%88%E6%9C%89%E7%A1%AC%E4%BB%B6%E5%86%8D%E5%A1%AB%EF%BC%89%EF%BC%9A%0A%0A%E5%8F%AF%E9%99%84%E6%88%AA%E5%9B%BE%E6%88%96%E5%8E%9F%E5%A7%8B%E5%B8%A7%EF%BC%8C%E8%AF%B7%E5%85%88%E9%81%AE%E4%BD%8F%E7%94%A8%E6%88%B7%E5%90%8D%E3%80%81%E8%B7%AF%E5%BE%84%E5%92%8C%E8%AE%BE%E5%A4%87%E5%BA%8F%E5%88%97%E5%8F%B7%E3%80%82)，或者在视频评论区留一句也行。**跑通了也欢迎告诉我**，尤其是 Windows、macOS 和实体传感器的结果。

下面是写法示例，按你的实际情况改就行。

> Windows 11，Python 3.12。demo 是 6/6，故障测试是 5/6。窗口缩小后最后一列换行了。

> Linux，SHT31，地址 0x44。三次里有一次超时。适配器型号、运行命令和原始输出见截图。

卡在安装也可以直接反馈，贴出命令和最后几行报错就够了。发截图前请遮住用户名、个人路径和设备序列号。

---

**想看源码？** [sensorlab.py](sensorlab.py) 是可以单独读的命令行程序。[完整实验包](SensorLab-0.3.zip) 另附 11 项 Python 测试、DS18B20 的 C 语言实验、通用 RV32 实验和 24 份 ESPHome 配置。配置示例和已实现的传感器模型分开统计，当前演示覆盖首页图中的六种。
