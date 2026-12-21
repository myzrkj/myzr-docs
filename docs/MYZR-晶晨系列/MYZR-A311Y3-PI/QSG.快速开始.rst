.. raw:: html

   <style>
   h1 {
       color: #4CAF50;
   }
   </style>


快速开始
========

准备开发板、支持 9 V PD 的电源、USB 数据线和装有串口终端的电脑。需要显示时，将显示器接到 HDMI 输出 J4。需要联网时，将网线接到 RJ45。

连接串口并启动
--------------

1. 用 USB 数据线连接电脑与板上 ``CON2``。在 Windows 设备管理器的“端口”中查找 CH340 对应的 COM 号。Linux 可查看 ``/dev/ttyUSB*``。
2. 打开串口终端，设置 ``921600 baud``、``8`` 数据位、无校验、``1`` 停止位，关闭硬件和软件流控。
3. 将电源接到 ``CON1``。观察 U-Boot 和内核日志。按回车唤出登录提示或 Shell 提示符，按镜像随附的账户说明登录。维护时在板端执行以下命令。

   .. code-block:: bash

      uname -r
      tr '\000' '\n' < /proc/device-tree/compatible
      findmnt -no SOURCE,FSTYPE /
      systemctl --failed --no-pager

4. 本手册所用 BSP 的内核版本为 ``6.12.69-amlogic``，设备树标识为 ``a9_a311y3_by401-4g-v1``，根文件系统为 ``/dev/system`` 上的 ext4。正常启动后检查失败单元列表。

串口无输出时先区分 CON1 电源口和 CON2 调试口，再核对线缆数据功能、CH340 驱动及端口占用。输出乱码时将波特率重新设为 ``921600``。若板上无可启动固件，按 :doc:`L61269-MFG.刷机手册` 准备适配镜像和下载连接。
