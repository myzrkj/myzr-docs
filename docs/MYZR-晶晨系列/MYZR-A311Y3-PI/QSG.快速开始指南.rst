.. raw:: html

   <style>
   h1 {
       color: #4CAF50;
   }
   .wy-table-responsive table.qsg-table {
       width: 100%;
   }
   .wy-table-responsive table.qsg-table td:first-child {
       width: 26%;
   }
   .wy-table-responsive table.qsg-table td {
       white-space: normal;
   }
   </style>


快速开始指南
============

本手册以 MYZR-A311Y3-PI RevA 为例，介绍如何连接开发板、从板载存储启动系统，并通过 HDMI 显示器或调试串口确认启动结果。已备好电源和线缆时，可直接跳到 :ref:`a311y3-qsg-setup`。

.. image:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/正面.png
   :alt: MYZR-A311Y3-PI 开发板
   :width: 65%
   :align: center

.. contents:: 本页目录
   :local:
   :depth: 1

开发板简介
----------

MYZR-A311Y3-PI 是一款基于晶晨 A311Y3 的单板计算机，可用于开发多媒体终端、机器视觉和边缘 AI 应用。板卡尺寸约为 85 mm × 56 mm。

**处理器与存储**

* 八核 CPU，包含 2 个 Arm Cortex-A78 核心和 6 个 Arm Cortex-A55 核心。
* Arm Mali-G625 MC1 GPU 和 8 TOPS NPU。
* 本例开发板配备 4 GB 内存和 64 GB eMMC，支持 MicroSD（TF）卡扩展。

**板载接口**

* 显示与采集：1 路 Micro HDMI 输出、2 路 MIPI DSI 显示接口、2 路 MIPI CSI 摄像头接口和 2 个麦克风。
* 网络与扩展：1 个千兆网口、Wi-Fi、蓝牙、2 个 USB 3.0 接口、2 个 USB 2.0 接口、1 个 PCIe 接口和 40 针扩展排针。
* 供电与调试：2 个 USB-C 接口，分别用于电源输入和串口调试。

认识开发板
----------

将开发板正面朝上，网口和 USB Type-A 接口朝向自己。沿左侧从上到下依次是电源输入口 ``CON1``、白色 RTC 备电插座 ``J5``、调试口 ``CON2`` 和 Micro HDMI 接口 ``J4``。

.. figure:: images/qsg-reva-front.jpg
   :alt: RevA 正面，左侧为 CON1、J5、CON2 和 J4，右侧排针旁为 K2，靠近 USB 接口的是 K3
   :width: 100%
   :align: center

   图 1　MYZR-A311Y3-PI 正面接口与按键

.. attention::

   电源接口 CON1（Power In）和电脑调试线接口 CON2（Debug）的形态相同，都是 USB-C 接口。将电源误接到调试口可能损坏开发板。

翻到背面，将网口和 USB Type-A 接口转向右侧。左侧的金属卡座 ``J6`` 用于插入 TF 卡。首次从板载存储启动时，请将卡座留空。

.. figure:: images/qsg-reva-back.jpg
   :alt: RevA 背面，左侧为 J6 TF 卡座，上方为 CH340 串口芯片
   :width: 100%
   :align: center

   图 2　MYZR-A311Y3-PI 背面卡座与调试串口芯片

.. figure:: ../../../image/MYZR-晶晨系列/MYZR-A311Y3-PI/侧面.png
   :alt: 从网口一侧看，依次为 RJ45 网口、蓝色 USB 3.0 双层插座和黑色 USB 2.0 双层插座
   :width: 75%
   :align: center

   图 3　从左至右依次为千兆网口 U19、USB 3.0 插座 J2 和 USB 2.0 插座 J1

开始前的准备
------------

**1. 开箱检查**

按订单和装箱单清点物品。若电源或线缆需自备，请按下表核对规格。已预装配套 Linux 镜像时可跳过烧录步骤。

.. list-table:: 表 1　开箱与启动条件检查
   :header-rows: 1
   :class: qsg-table

   * - 项目
     - 检查内容
   * - 开发板
     - 核对板上型号和版本，本例丝印为 ``MYZR-A311Y3-PI-RevA``。
   * - 调试线
     - USB-A 转 USB-C 的数据线一条，用于调试。
   * - 烧录线
     - 双头 USB-A 的数据线一条，用于刷机。

**2. 准备配件**

首次启动建议至少选择一种观察方式。使用显示器可以直接操作桌面，使用串口可以记录从上电开始的完整日志。两种方式可同时使用。

.. list-table:: 表 2　按用途准备的配件
   :header-rows: 1
   :class: qsg-table

   * - 用途
     - 所需配件
   * - 查看桌面
     - 带 Micro HDMI 接口线缆的显示器。样板使用 1920 × 1080、60 Hz 显示模式。
   * - 操作桌面
     - USB 鼠标，输入文字时可另接 USB 键盘。
   * - 串口调试
     - Windows 电脑和一条支持数据传输的 USB-C 数据线（MYZR-A311Y3-PI-RevA 标配）。
   * - 有线联网
     - 网线和可用的路由器或交换机端口。

**3. 获取软件和工具**

从产品资料网盘获取与板卡版本、内存容量匹配的资料。若只使用预装系统，可跳过镜像下载、烧录和编译工具安装。

.. list-table:: 表 3　开发资料、软件和工具
   :header-rows: 1
   :class: qsg-table

   * - 项目
     - 获取位置与用途
   * - 硬件资料
     - 在 ``2.硬件资料`` 中查找配套原理图，结合 :doc:`HM.硬件手册` 核对接口定义。
   * - 串口终端
     - 在 Windows 电脑上准备 Tera Term 等支持 921600 波特率的串口终端。
   * - 系统镜像
     - 向交付方获取配套的完整烧录包 ``aml_upgrade_package.img``。
   * - 烧录工具
     - 从 ``1.通用资料\1.3-工具`` 获取 ``V3_Tool_Setup.zip``，按 :doc:`V3.烧录工具安装指南` 安装。
   * - 源码与工具链
     - 从 ``3.软件资料\linux-6.12.69`` 获取源码和工具链，按 :doc:`L61269-MM.编译手册` 构建镜像。

.. _a311y3-qsg-setup:

连接并启动系统
--------------

以下六步适用于已在板载存储中写入系统镜像的开发板。接线时先断开主电源，完成前四步后再供电。

**1. 确认启动方式**

取出背面 ``J6`` 中的 TF 卡，拔下 ``J1`` 上的 USB 烧录线。保持 ``K2`` 松开，开发板上电后将优先从板载存储启动。

**2. 连接 USB 调试线（可选）**

用 USB 数据线连接开发板的 ``CON2`` 和 Windows 电脑。打开“设备管理器”，展开“端口（COM 和 LPT）”，找到 ``USB-SERIAL CH340``。下图中的 ``COM5`` 仅为示例，请选择电脑实际显示的 COM 号。

.. figure:: images/win_device_manager_comx.png
   :alt: Windows 设备管理器中显示 USB-SERIAL CH340（COM5）
   :align: center

   图 4　查看调试串口的 COM 号

打开串口终端，选择上一步找到的 COM 口。设置波特率为 ``921600``，数据位为 ``8``，校验位为“无”，停止位为 ``1``，关闭硬件和软件流控。打开串口，等待开发板上电。

**3. 连接 HDMI 显示器（可选）**

将线缆的 Micro HDMI 插头插入开发板 ``J4``，另一端接显示器。

**4. 连接鼠标（可选）**

将 USB 鼠标插入蓝色的 ``J2``。需要键盘时，可将键盘接到 ``J2`` 的另一个插口。

**5. 接通电源**

将 USB-PD 电源的 USB-C 接头连接到开发板的电源输入接口上（丝印 ``CON1``）。上电后，``CON2`` 附近的红色指示灯亮起。若串口出现 ``Hit any key to stop autoboot``，请等待倒计时结束，U-Boot 将自动启动 Linux。

**6. 确认开发板启动完成**

* **显示器**：使用带桌面的镜像时，等待 Weston 桌面出现。移动鼠标，确认屏幕上的指针跟随移动。
* **调试串口**：等待启动日志输出完成后按回车键。以下为 Yocto Linux 开发镜像自动登录后的示例。

.. code-block:: text

   root@mesona9-by401-6:~#

在 Linux 提示符下执行 ``uname -r`` 查看内核版本，再执行 ``systemctl is-system-running`` 检查系统服务的总体状态。以下示例中，``running`` 表示系统已正常进入运行状态。

.. code-block:: console

   # uname -r
   6.12.69-amlogic
   # systemctl is-system-running
   running

补充说明
--------

**1. 启动方式与下载模式**

``K2`` 用于选择 USB 刷机，``K3`` 用于复位。根据要执行的操作选择接线和启动方式。

.. list-table:: 表 4　启动与刷机操作
   :header-rows: 1
   :class: qsg-table

   * - 用途
     - 操作
   * - 从板载存储启动
     - 取出 TF 卡，断开 USB 烧录线，松开 ``K2`` 后上电，等待自动启动。
   * - 进入 U-Boot
     - 在串口倒计时内按任意键，出现 ``a9_by401#`` 后可输入 ``boot`` 继续启动。
   * - U-Boot 下载
     - 将电脑连接至 ``J1`` 的 USB D 下载口，在 ``a9_by401#`` 下输入 ``adnl`` 进入下载模式。
   * - Boot ROM 下载
     - 按 :doc:`L61269-MFG.刷机手册` 确认下载口，按随板说明操作 ``K2`` 进入 USB 刷机模式。

**2. 调试串口与启动排查**

* **找不到 COM 口**：确认数据线接在 ``CON2`` 且支持数据传输。若 Windows 未能识别 CH340，请安装 `沁恒 CH340 Windows 驱动 <https://www.wch.cn/downloads/CH341SER_EXE.html>`_ 后重新连接。
* **串口无输出或乱码**：核对电源、COM 号和 ``921600 8N1`` 设置，关闭流控及其他占用该端口的程序。
* **显示器无信号**：检查 ``J4`` 接线和显示器输入源。通过串口确认是否已进入 Linux，再按 :doc:`L61269-SVM.系统验证手册` 检查 HDMI 输出。
* **进入 Emergency Shell**：保存从上电开始的串口日志，按 :doc:`L61269-BM.启动手册` 检查镜像与分区挂载状态。

**3. 连接扩展配件**

下列组合来自 RevA 样板测试。连接屏幕、摄像头或 PCIe 转接板前，请先断电，核对排线触点方向和镜像配置。

.. list-table:: 表 5　扩展配件与应用示例
   :header-rows: 1
   :class: qsg-table

   * - 配件
     - 板端接口
     - 应用示例
   * - 微雪 7-DSI-TOUCH-C
     - U30
     - 使用双屏配置，DSI 输出 1024 × 600，J4 同时输出 1920 × 1080。
   * - IMX462 摄像头
     - U27
     - 通过 ISP 获取 1920 × 1080 的 NV12 图像。
   * - OV5640 摄像头
     - U28
     - 获取 1920 × 1080 的 UYVY 图像，与 U27 组合进行双摄预览。
   * - PCIe 转接板与 NVMe SSD
     - J3
     - 通过 16 针排线连接配套转接板，扩展本地存储。

双屏显示、摄像头预览和存储读写的操作与判定方法见 :doc:`L61269-SVM.系统验证手册`。

技术支持与保修
--------------

需要开发资料或技术支持时，请通过 :doc:`POI.产品订购信息` 联系明远智睿销售经理。反馈启动问题时，请提供板卡型号、硬件版本、镜像文件名、接线照片和完整串口日志。

保修范围和期限以购买时的销售合同或随附保修文件为准。办理售后时请准备订单信息和产品序列号。
