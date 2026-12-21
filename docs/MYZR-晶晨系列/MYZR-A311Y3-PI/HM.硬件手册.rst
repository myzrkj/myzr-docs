.. raw:: html

   <style>
   h1 {
       color: #4CAF50;
   }
   </style>


硬件手册
=========

1.电源电路（PMIC + DC-DC）
--------------------------

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/1.png
   :alt: 1.png

PMIC_Charger电源按键（POWER KEY）电路如下，PMIC_POWERKEY 信号需靠近 PMIC 放置：

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/2.png
   :alt: 2.png

#. Power_Key系统由板载 Power In 电源输入座接入外部 9V 直流电源（亦可经 USB Type-C 供电）。

#. 主电源管理采用IP6232（U3，BGA139）PMIC，配合多路 DC-DC（如 L7066、SY8105IADC、WS4634CB 等）产生 SoC 所需的 VDD_A55 / VDD_A78 / VDD_GPU / VDD_NPU / VDD_DDR / VDDIO_1V8 等多路电源。

#. 一路 9V 经 DC-DC 与 LDO 生成 3.3V / 5V  等电压，分别给 SoC 与板载外设供电；PMIC 通过 PMIC_POWERKEY、PWR_CTL、PMIC_IRQ 等信号与 SoC 交互，实现上电时序与电源管理。

2.BOOT Mode 启动模式电路
------------------------

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/3.png
   :alt: 3.png

BOOT_Mode启动介质优先级由 POC5/POC2/POC1（对应 GPIO B_5 / B_2 / B_1）三位配置决定，可选 SDcard、USB、SPINOR、eMMC、SPINAND、NAND 等多种启动组合。原理图配置表如下：

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/4.png
   :alt: 4.png

BOOT_POC_TableA311Y3 启动时需要先读取 BOOT 模式配置。本设计中通过Power ON Config电路（按键 K2 将USB_BOOT信号下拉到地，配合上拉电阻选择启动介质）决定是否从 USB 启动；USB_BOOT信号连接至 SoC 的 POC1 引脚。系统支持 eMMC、SPI NAND、SD 卡、USB 等多种启动方式，具体配置组合以原理图 POC 配置表为准。

3.复位电路
----------

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/5.png
   :alt: 5.png

Reset_Circuit系统复位按键（RESET KEY）电路由按键 K3、限流电阻 R27（100Ω）、滤波电容 C65 与 ESD 保护器件（D12/ESD5451N）组成，复位信号CPU_RST送入 SoC 完成硬件复位。此外，PMIC 亦提供复位输出（RESET/OD），RTC 模块提供 RTC_INT 中断唤醒输入。

4.eMCP 内存&存储电路
--------------------

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/6.png
   :alt: 6.png

#. 存储用的是EMCP芯片，此芯片由LPDDR+EMMC组合而成。

#. LPDDR4_4x_1x32bit板载LPDDR4X 4GB（或 LPDDR5 4GB）内存（U2A~U2E 等），通过 32bit 数据总线与 A311Y3 的 DDR 控制器连接。

#. DDR 电源包括 VDDQ_DDR、VDD2H/VDD2L、VDD1_1V8_DDR 等，由 PMIC 的 DC-DC 与 LDO 提供。

#. 地址/命令/时钟/数据/Strobe（DQS）信号均需严格按高速信号规则设计。

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/7.png
   :alt: 7.png

#. eMMCeMMC（U2F）通过 8bit 数据总线与 SoC 连接，信号包括 EMMC_CLK、EMMC_CMD、EMMC_D0~D7、EMMC_DS、EMMC_RST 等。

#. 供电包括 VCC_3V3、VCC_1V8（VCCQ）等。

5.SPI NAND Flash 电路
---------------------

SPI NAND / SPI NOR Flash 为本板板载存储器件（原理图中未单独画出电路符号）；其与 eMMC 共用 SoC 的 BOOT_D0~D7 总线（引脚功能复用关系如下），并通过 POC 配置实现从 SPINAND / SPINOR 启动。

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/8.png
   :alt: 8.png

#. SPI_NAND_Signals复用信号：EMMC_D0//SPINF_MO_D0~EMMC_D7//SPINF_D7、EMMC_CLK//NAND_WEN_CLK、EMMC_CMD//NAND_REN_WR//SPINF_CLK等（见原理图 GPIOB_x 定义）。

6.TF 卡（MicroSD）电路
----------------------

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/9.png
   :alt: 9.png

#. MicroSDTF 卡通过 SDIO 总线（SD_CLK、SD_CMD、SD_D0~D3、CARD_DET）连接，板载 ESD 保护器件（ESD5451N 等）。

#. 卡供电由 GPIO 控制的电源开关（WPM2092N）管理，支持卡检测（CARD_DET / TF card status）。

7.以太网接口电路
----------------

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/10.png
   :alt: 10.png

#. RGMII_10_100_1000Mbps_Ethernet板载Realtek RTL8211F千兆以太网 PHY（U19 等），通过 RGMII 接口与 SoC 连接。

#. 信号包括 RGMII_RXD0~3、RXDV、RX_CLK、TXD0~3、TX_CLK、TXCTL、MDIO、MDC 等；经网络变压器（L23 等）接 RJ45 座。

#. PHY 需外挂 25MHz 晶振，供电包含 ENET0_VDD1V0、ENET0_AVDD1V0、ENET0_DVDD3V3 等。

#. RJ45 指示灯按原理图连接（Green / Yellow）。

8.WiFi / BT 模块电路
--------------------

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/11.png
   :alt: 11.png

#. SDIO_WIFI板载 W265S1 / W265S2-M 系列 WiFi+BT 模块（U23/U25），WiFi 通过 SDIO 总线（WIFI_SDIO_D0~D3、CLK、CMD）连接，BT 通过 UART（BT_UART_A_TX/RX/CTS/RTS）与 PCM（BTPCM_DIN/DOUT/SYNC/CLK）连接。

#. 天线接口为 UFL 座（U24 2.4G、另一路 2.4G&5G），模块使能/唤醒信号包括 WIFI_EN、WIFI_PWREN、HOST_WAKE_BT、BT_WAKE_HOST、WIFI_WAKE_HOST、BT_EN 等。

9.Debug 调试串口电路
--------------------

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/12.png
   :alt: 12.png

#. DebugDebug 调试口为板载 UART 接口（经电平转换 U9/U10/U11），用于系统调试与日志输出。

10.USB2.0 接口电路
------------------

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/10-1.png
   :alt: 10-1.png

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/10-2.png
   :alt: 10-2.png

#. USB2.0_x2板载两路 USB2.0 接口，其中HUB_DM3/DP3是USB boot and adb debug，电源开关采用 SY6280AAC 等限流开关。

#. DP/DM 信号为高速差分信号。

11.USB3.0 接口电路
------------------

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/11-1.png
   :alt: 11-1.png

#. USB3.0_x2板载两路 USB3.0 接口（Type-A 座），包含 SuperSpeed 差分对（TX/RX）及 USB2.0 兼容信号，板载 ESD 保护（ESD5304D）与电源开关（SY6280AAC）。

12.PCIe 接口电路
----------------

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/12-1.png
   :alt: 12-1.png

#. PCIE_16Pin_FFC_FPC开发板通过 16Pin FFC/FPC 连接器引出 PCIe 信号，可外接 4G/5G 等扩展模块。

13. MIPI CSI 摄像头接口电路
---------------------------

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/13-1.png
   :alt: 13-1.png

#. mipiCSI_Camera板载 MIPI CSI 连接器（mipiCSI connector A/B），支持多路摄像头接入，需 5V / 3.3V / 1.8V 供电。

#. 摄像头模块的 I2C 控制总线与 MIPI 差分数据/时钟信号并行引出。

14.MIPI DSI 显示接口电路
------------------------

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/14-1.png
   :alt: 14-1.png

#. mipiDSI_Panel板载 MIPI DSI 连接器（mipiDSI connector A/B），支持 MIPI 屏接入（带触摸），需 5V / 3.3V / 1.8V 供电。

#. 触摸屏通过 I2C 总线与 SoC 通信。

15.HDMI 2.0 TX 接口电路
-----------------------

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/15-1.png
   :alt: 15-1.png

#. HDMI2.0_TX板载 HDMI Type-A 座（J4），由 A311Y3 的 HDMI TX 信号直接引出，包含 3 组 TMDS 差分对（TX0/1/2）+ 时钟对（TXC），以及 DDC（SDA/SCL）、HPD、CEC、eARC 等信号。

#. eARC 接收经 3.3Ω 电阻端接（R188/R189）。

16.音频电路（MIC / AUDIO）
--------------------------

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/16-1.png
   :alt: 16-1.png

#. MIC板载 MIC 输入（MIC_P/MIC_N）与音频接口，相关信号经 ESD 保护（ESD5451N）引出。

#. 音频编解码与功放电路按参考设计连接。

17.RTC 实时时钟电路
-------------------

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/17-1.png
   :alt: 17-1.png

#. RTC_IC板载RS4C85063ATUE（U36，MSOP8）RTC 芯片，外挂32.768kHz晶振（Y4），由电池（J5 座 / BAT54C 二极管）供电，掉电后维持计时。

#. RTC 通过 I2C（SCL/SDA）与 SoC 通信，并提供 RTC_INT 中断、RTC32K_CLKOUT 输出。

#. 注意：RTC 芯片须使用推挽（push-pull）模式的 CLKOUT 引脚；I2C 地址读 0xA3 / 写 0xA2。

18.风扇
-------

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/18-1.png
   :alt: 18-1.png

#. 可以调速，向主板或控制器反馈风扇的实时转速

19.40Pin GPIO 扩展接口
----------------------

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/19-1.png
   :alt: 19-1.png

#. Raspberry_Pi_GPIO_pinout开发板引出 40Pin GPIO 排针（兼容树莓派引脚布局），包含 UART、I2C、SPI、PWM、GPIO 等信号，方便外设扩展。
