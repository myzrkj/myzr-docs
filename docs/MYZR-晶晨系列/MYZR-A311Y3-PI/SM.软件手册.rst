.. raw:: html

   <style>
   h1 {
       color: #4CAF50;
   }
   </style>


软件手册
========

Linux 6.12.69 / Yocto 4.0
------------------------------

本文使用 AArch64 的 Yocto Project 4.0（kirkstone）BSP。产品适配延用构建机型 ``mesona9-by401-6.12-a64`` 和设备树标识 ``a9_a311y3_by401-4g-v1``。选择固件时按 MYZR-A311Y3-PI 的硬件版本和实际内存配置核对交付镜像。

.. toctree::
   :maxdepth: 1

   L61269-UM.用户手册
   L61269-MFG.刷机手册
   L61269-SVM.系统验证手册
   L61269-MM.编译手册
   L61269-VCTR.视频编解码能力测试报告

参考资料
--------

- Amlogic《Linux Yocto 4.0 BSP A311Y3 Release Notes》，202610，Rev. 0.1，2026 年 11 月 3 日。参考其代码获取、构建流程、下载工具与外设测试方法。
- 《MYZR_A311Y3_PI RevA 原理图》，2026 年 10 月 19 日。用于核对接口位号、供电和信号路由。
