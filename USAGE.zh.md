# SensorLab 0.3 · 传感器双向测试台

**先选方向**。手上有传感器，用 read 读取。要测试另一块主控的程序，用 serve 或 bridge 模拟器件。没有硬件，用 target 启动一颗独立运行的虚拟传感器。

## 开始使用

在 Linux 的解压目录打开终端。已测 Linux x86-64、Python 3.12。Windows 原生串口未测，WSL 需要另行映射 USB。

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r cli.txt
python sensorlab.py
python sensorlab.py ports
```

默认界面只读模拟数据。ports 枚举串口及 Linux 总线设备，不会盲发探测命令。PASS 代表帧满足本项目的解析条件。检查传感器是否准确需对照已知输入。CHECK 也可能来自总线冲突、地址、线序、供电、量程、预热或超时。

## A · 两个终端直接对测

两个终端都先激活环境。A 运行下列任一命令，记下 READY 后的端口。B 使用实际返回的端口替换示例值。Ctrl+C 关闭模拟端。

| 终端 A，传感器 | 终端 B，独立读取程序 |
|---|---|
| `python sensorlab.py target MH-Z19 --value 822` | `python sensorlab.py read MH-Z19 --port /dev/pts/3` |
| `python sensorlab.py target TMP102 --value -9.5` | `python sensorlab.py read TMP102 --port sim:/dev/pts/3` |
| `python sensorlab.py target MAX6675 --value 81.25` | `python sensorlab.py read MAX6675 --port sim:/dev/pts/3` |

MH-Z19 使用原始二进制请求与回应，模拟 CO₂ 查询 86，温度固定 25°C。不响应校准和量程写入。另两种使用实验台自定义传输，ASCII 十六进制加换行，49480002 代表 I²C 地址 48 指针 00 读两字节，530000 代表 SPI 时钟读两字节，回复 + 和数据或 - 拒绝。仅限单客户端，用于对测协议逻辑，不含总线波形。

## B · 电脑读取实体器件

需预先确认适配器、电平和器件型号。Linux I²C 使用 i2c-dev 原始事务，SPI 使用 spidev。普通 USB-TTL 仅适用 UART。使用独占端口，勿选系统控制台。地址为七位十六进制。下列各行独立运行，设备号按 ports 结果替换。

```sh
python sensorlab.py read MH-Z19 --port /dev/ttyUSB0 --count 3
python sensorlab.py read TMP102 --port /dev/i2c-1
python sensorlab.py read SHT31 --port /dev/i2c-1
python sensorlab.py read SHT40 --port /dev/i2c-1
python sensorlab.py read BH1750 --port /dev/i2c-1
python sensorlab.py read MAX6675 --port /dev/spidev0.0
```

- MH-Z19 按 B 版查询帧，9600 8N1，超时 1.2 秒，检查帧头和校验和。开串口可能触发某些开发板重启。
- SHT31 与 SHT40 都用 0x44，请分开；BH1750 为 0x23，TMP102 为 0x48 普通模式。读取会写入测量指令或寄存器指针。不要向未知设备发送。
- MAX6675 使用模式 0，250 kHz，MSB 先行。断偶标志会报错。SPI 没有 ACK，读零时无法可靠区分 0°C 和 MISO 卡低，提示 CHECK。使用专用总线，避免互相驱动。
- 退出码 0 表示全部样本可解析，1 表示异常。原 DS18B20 仍保留在 make test 和 make rv 中，本版无实物 1-Wire 适配器。

## C · 电脑扮演传感器，供另一块开发板查询

### UART

```sh
python sensorlab.py serve MH-Z19 --port /dev/ttyUSB0 --ppm 620
```

电脑 USB 转 TTL 串口与对端 UART 交叉接 TX/RX，共地，确认双方电平兼容。对端必须主动发 FF 01 86 00 00 00 00 00 79。预期 FF 86 02 6C 41 00 00 00 CB。模拟器只支持这条读命令。不要接 RS-232 正负电压。对端可参考 examples/MH-Z19.yaml，注意传感器预热策略及配置命令。

### I²C 和 SPI

普通 PC 通常缺少可当从机的接口。实验固件 bridge/SensorBridge/SensorBridge.ino 目标为 Arduino-ESP32 3.x 的 ESP32-S3 板，使用外置 USB-UART 控制台，115200 8N1，USB CDC On Boot 关闭。需在 Arduino IDE 选择对应开发板、编译和上传。本次未编译、未接板验证。不要将这份桥接固件烧到负责运行 ESPHome 的读数主控上。

| 方向 | ESP32-S3 桥 | 对端主控示例 esp32dev |
|---|---|---|
| TMP102 从机 | GPIO8 SDA，GPIO9 SCL | GPIO21 SDA，GPIO22 SCL |
| MAX6675 从机 | GPIO12 SCK，GPIO13 MISO，GPIO10 CS | GPIO18 SCK，GPIO19 MISO，GPIO23 CS |

两板断电核对引脚、共地，3.3V 逻辑，I²C 上拉至 3.3V。双方各自供电，不并接电源输出。SPI 仅一主一从，先用低速模式 0、16 个时钟，片选之间留出重新装载时间。S3 使用硬件外设响应时钟，PC 只设置数据。

```sh
python sensorlab.py bridge TMP102 --port /dev/ttyUSB0 --value -9.5
python sensorlab.py bridge MAX6675 --port /dev/ttyUSB0 --value 81.25
```

测试时一次选一种。ACK 只确认桥收到设定值。对端读取寄存器 0 应得到 F6 80，或 SPI 得到 0A 28。SPI 已排队的首帧可能保留旧值，请丢弃第一帧。重开控制台若复位会恢复默认值。桥只模拟测量值，未实现完整配置、报警、错误与转换状态机。

## 复测与边界

- 运行 python -m unittest discover -s tests -v 检查 11 个测试，包括独立进程双向通信和伪串口。data/tests.txt 包含测试记录。
- 完整包内参阅 docs-base.md、docs/index.html 与 docs/design.md
- ESPHome 的 24 份 YAML 沿用上一版验证记录。模拟程序与这些驱动的实物互操作仍需验证。
- 实物验收顺序建议先用一对 USB-TTL 测 MH-Z19，再用逻辑分析仪核对 TMP102 的 ACK 和字节顺序、MAX6675 的片选与有效采样沿。记录硬件型号、总线编号、速率、原始帧、参考输入和误差。未完成这些步骤前不作硬件通过结论。
