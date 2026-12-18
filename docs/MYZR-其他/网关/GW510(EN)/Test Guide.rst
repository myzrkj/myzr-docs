.. raw:: html

   <style>
   h1 {
       color: #4CAF50;
   }
   </style>


Test Guide
==========

Product Testing
---------------

Ethernet Port 1 Test
--------------------

**Test description** — Send ICMP packets from the board to a PC.

**Interface label** — J1

**System device** — /dev/eth0

**Test procedure**

1\. Connect the board’s Ethernet port to a router or switch with an Ethernet cable. The serial console shows the following message.

.. code-block:: text

   [emac_phy_link_adjust] EMAC Link Up

2\. ETH1 obtains an IP address automatically. Run the following command once the cable is connected.

.. code-block:: text

   ping www.baidu.com -c 3

3\. The test passes if the output reports ``0% packet loss``.

.. code-block:: text

   PING www.baidu.com (183.2.172.17): 56 data bytes
   64 bytes from 183.2.172.17: seq=0 ttl=54 time=7.503 ms
   64 bytes from 183.2.172.17: seq=1 ttl=54 time=7.163 ms
   64 bytes from 183.2.172.17: seq=2 ttl=54 time=7.386 ms
   
   --- www.baidu.com ping statistics ---
   3 packets transmitted, 3 packets received, 0% packet loss

Ethernet Port 2 Test
--------------------

**Test description** — Send ICMP packets from the board to a PC.

**Interface label** — J1

**System device** — /dev/eth1

**Test procedure**

1\. Connect the board’s Ethernet port to the computer’s Ethernet port. The serial console shows the following message.

.. code-block:: text

   [emac_phy_link_adjust] EMAC Link Up

2\. Connect ETH2 to the computer with an Ethernet cable. Use a terminal application such as Xshell to run ``ssh root@192.168.9.1``. No password is required.

SD Card Slot Test
-----------------

**Test description** — Insert a microSD (TF) card.

**Interface label** — U19

**System device** — /dev/mmcblk0, mmcblk0p1

**Test procedure**

1\. Insert the microSD card into the SD card slot. The board displays the following messages.

.. code-block:: text

   >> [Hal_CARD_SetBustiming] LS mode. <<
   SDMMC0 >> [Hal_CARD_SetBustiming] HS mode. <<

2\. Run the following command to view the SD card information.

.. code-block:: shell

   fdisk -l

The following is sample output.

.. code-block:: text

   Disk /dev/mmcblk0: 7388 MB, 7746879488 bytes, 15130624 sectors
   938 cylinders, 256 heads, 63 sectors/track
   Units: sectors of 1 * 512 = 512 bytes
   
   Device       Boot StartCHS    EndCHS        StartLBA     EndLBA    Sectors  Size Id Type
   /dev/mmcblk0p1 *  1023,255,63 1023,255,63       2048   15130623   15128576 7387M  c Win95 FAT32 (LBA)
   Partition 1 has different physical/logical start (non-Linux?):
   phys=(1023,255,63) logical=(0,32,33)
   Partition 1 has different physical/logical end:
   phys=(1023,255,63) logical=(938,40,40)

3\. Remove the microSD card. The following messages appear.

.. code-block:: text

   SDMMC0 >> [Hal_CARD_SetBustiming] LS mode. <<
   SDMMC0 >> [Hal_CARD_SetBustiming] DEFS mode. <<

The microSD hot-swap test passes if insertion and removal produce the expected messages.

RTC Test
--------

**Test description** — Read and set the time, then check that the RTC keeps the correct time after a power cycle.

**Interface label** — CON1

**System device** — /dev/rtc0

**Test procedure**

1\. Power on the board and run the following command to check the system clock.

.. code-block:: text

   date

Sample output follows.

.. code-block:: text

   Sat Jan  1 02:08:42 UTC 2000

2\. Run the following command to read the RTC.

.. code-block:: text

   hwclock

Sample output follows.

.. code-block:: text

   Sat Jan  1 02:09:02 UTC 2000

3\. Set the system time.

.. code-block:: text

   date -s "2025-5-14 10:30:00"

4\. Write the system time to the RTC and read it back with the following commands.

.. code-block:: text

   hwclock -w
   hwclock

5\. Power-cycle the board and run the following command to check that the RTC retained the time.

.. code-block:: text

   hwclock

Sample output follows.

.. code-block:: text

   Wed May 14 10:32:27 2025  0.000000 seconds

The test passes if the RTC time is close to the system time and continues to advance.

RS232 Test
----------

**Test description** — Jumper 232_TX1 to 232_RX1 and 232_TX2 to 232_RX2 to test serial loopback.

**Interface label** — 232_TX1, 232_RX1, 232_TX2, 232_RX2

**System device** — /dev/ttyS4, ttyS5

**Test procedure**

1\. Connect 232_TX1 to 232_RX1 with a jumper wire.

2\. Run the following command to enter the test directory.

.. code-block:: text

   cd /customer/app/

3\. Run the test program with the following command.

.. code-block:: text

   ./serial_test.out /dev/ttyS4 "www.myzr.com.cn"

Sample output follows.

.. code-block:: text

   Starting send data...finish
   Starting receive data:
   ASCII: 0x77          Character: w
   ASCII: 0x77          Character: w
   ASCII: 0x77          Character: w
   ASCII: 0x2e          Character: .
   ASCII: 0x6d          Character: m
   ASCII: 0x79          Character: y
   ASCII: 0x7a          Character: z
   ASCII: 0x72          Character: r
   ASCII: 0x2e          Character: .
   ASCII: 0x63          Character: c
   ASCII: 0x6f          Character: o
   ASCII: 0x6d          Character: m
   ASCII: 0x2e          Character: .
   ASCII: 0x63          Character: c
   ASCII: 0x6e          Character: n
   ASCII: 0x0          Character:

4\. Connect 232_TX2 to 232_RX2 with a jumper wire.

5\. Run the following command to enter the test directory.

.. code-block:: text

   cd /customer/app/

6\. Run the test program with the following command.

.. code-block:: text

   ./serial_test.out /dev/ttyS5 "www.myzr.com.cn"

Sample output follows.

.. code-block:: text

   Starting send data...finish
   Starting receive data:
   ASCII: 0x77          Character: w
   ASCII: 0x77          Character: w
   ASCII: 0x77          Character: w
   ASCII: 0x2e          Character: .
   ASCII: 0x6d          Character: m
   ASCII: 0x79          Character: y
   ASCII: 0x7a          Character: z
   ASCII: 0x72          Character: r
   ASCII: 0x2e          Character: .
   ASCII: 0x63          Character: c
   ASCII: 0x6f          Character: o
   ASCII: 0x6d          Character: m
   ASCII: 0x2e          Character: .
   ASCII: 0x63          Character: c
   ASCII: 0x6e          Character: n
   ASCII: 0x0          Character:

RS485 Test
----------

**Test description** — Use an RS485-to-USB adapter to connect the board to a computer and test transmission and reception.

**Interface label** — 485_A1, 485_B1, 485_A2, 485_B2, 485_A3, 485_B3

**System device** — /dev/ttyS2, ttyS6, ttyS7

**Test procedure**

1\. Connect the board to the computer with an RS485-to-USB adapter. Connect A to A and B to B.

2. Open the corresponding serial port in Xshell. Set the baud rate to 115200, with 8 data bits and 1 stop bit.

3. Run the following command to enter the test directory.

.. code-block:: text

   cd /customer/app/

4\. Run the following command to start the test.

.. code-block:: text

   ./serial_test.out /dev/ttyS2 "www.myzr.com.cn"

The RS485 serial terminal shows the following output.

.. code-block:: text

   www.myzr.com.cn

5\. Type ``123`` in the RS485 serial terminal. The characters do not echo locally. They appear on the board’s terminal.

.. code-block:: shell

   root@myzr:/customer/app# ./serial_test.out /dev/ttyS6 "www.myzr.com.cn"
   Starting send data...finish
   Starting receive data:
   ASCII: 0xbf          Character: ¿
   ASCII: 0x7f          Character:
   ASCII: 0xfb          Character:
   ASCII: 0xbf          Character: ¿
   ASCII: 0xfe          Character: þ
   ASCII: 0xbf          Character: ¿
   ASCII: 0xbe          Character: ¾
   ASCII: 0x80          Character:
   ASCII: 0x31          Character: 1
   ASCII: 0x32          Character: 2
   ASCII: 0x33          Character: 3
   SCII: 0xd          Character:

6\. Repeat the same procedure for 485_A2 and 485_B2 on ttyS6, and for 485_A3 and 485_B3 on ttyS7.

Relay Test
----------

**Test description** — Toggle the GPIO pins high and low to check relay actuation.

**Interface label** — j8, j9

**System device**

**Test procedure**

1\. Run the following commands to toggle the GPIO pin for the J8 relay.

.. code-block:: text

   JavaScript
   echo 121 > /sys/class/gpio/export
   echo out > /sys/class/gpio/gpio121/direction
   echo 1 > /sys/class/gpio/gpio121/value
   echo 0 > /sys/class/gpio/gpio121/value

Listen for the relay to click.

2\. Run the following commands to toggle the GPIO pin for the J9 relay.

.. code-block:: text

   JavaScript
   echo 122 > /sys/class/gpio/export
   echo out > /sys/class/gpio/gpio122/direction
   echo 1 > /sys/class/gpio/gpio122/value
   echo 0 > /sys/class/gpio/gpio122/value

Listen for the relay to click.

LED Test
--------

**Test description** — Set the GPIO pins high and low to verify that the LEDs turn on and off.

**Interface label** — P3

**System device** — LED

**Test procedure**

1\. Run the following commands to set the middle LED’s GPIO pin high.

.. code-block:: text

   JavaScript
   echo 98 > /sys/class/gpio/export
   echo out > /sys/class/gpio/gpio98/direction
   echo 1 > /sys/class/gpio/gpio98/value

The middle LED should turn on.

2\. Run the following commands to set the middle LED’s GPIO pin low.

.. code-block:: shell

   echo 0 > /sys/class/gpio/gpio98/value

The middle LED should turn off.

3\. Run the following commands to set the bottom LED’s GPIO pin high.

.. code-block:: text

   JavaScript
   echo 82 > /sys/class/gpio/export
   echo out > /sys/class/gpio/gpio82/direction
   echo 1 > /sys/class/gpio/gpio82/value

The bottom LED should turn on.

4\. Run the following commands to set the bottom LED’s GPIO pin low.

.. code-block:: shell

   echo 0 > /sys/class/gpio/gpio82/value

The bottom LED should turn off.

4G
---

**Test description** — Once the 4G connection is established, send ICMP packets from the board to an internet host to verify connectivity.

**Interface label** — U38

**System device**

**Test procedure**

1\. Run the ping test.

.. code-block:: shell

   ping www.baidu.com -c 3

2\. The test passes if the output reports ``0% packet loss``.

.. code-block:: text

   PING www.baidu.com (183.2.172.17): 56 data bytes
   64 bytes from 183.2.172.17: seq=0 ttl=54 time=7.503 ms
   64 bytes from 183.2.172.17: seq=1 ttl=54 time=7.163 ms
   64 bytes from 183.2.172.17: seq=2 ttl=54 time=7.386 ms
   
   --- www.baidu.com ping statistics ---
   3 packets transmitted, 3 packets received, 0% packet loss

Wi-Fi Test
----------

**Test description** — Once Wi-Fi is connected, send ICMP packets from the board to an internet host to verify connectivity.

**Interface label** — U41

**System device** — wlan0

**Test procedure**

1\. Connect the Wi-Fi antenna to U40.

.. image:: ../../../../image/MYZR-其他/网关/GW510/把WIFI天线连接到”U40”接口上.png
   :alt: 把WIFI天线连接到”U40”接口上.png
   :width: 100%

2\. In the web interface, select station (STA) or access point (AP) mode.

Bluetooth
---------

**Test description** — Once the gateway is connected, exchange data between the gateway and the node to verify the connection.

**Interface label** — U53

**System device** — /dev/ttyS3

**Test procedure**

**Connect two boards. Use the Bluetooth module in G (mesh) mode for the gateway and the module in N (mesh) mode for the node.**

1\. Run the following commands in both terminals to enter the test application directory.

.. code-block:: text

   JavaScript
   cd /customer/app

2\. Run the following command in the gateway terminal.

.. code-block:: shell

   ./wg

The following output confirms that the gateway is connected to the node.

.. code-block:: text

   ===== Bluetooth Gateway Config Tool (Linux) =====
   Serial port /dev/ttyS3 opened successfully (Baudrate: 4098)
   
   ===== Step 1: Read Gateway Info =====
   Send: E9 FF 0C
   Recv: 1C 00 91 8B 01 AE 24 1C D2 6E BC B0 8E EA B1 B9 C8 EC D1 8A A3 00 00 00 11 22 33 44 00 00 03 00 91 8C 01
   
   ===== Step 2: Set Gateway Key =====
   Send: E9 FF 09 AE 24 1C D2 6E BC B0 8E EA B1 B9 C8 EC D1 8A A3 00 00 00 11 22 33 44 01 00
   Recv: 06 00 91 9A 11 22 33 44
   
   ===== Step 3: Set Gateway Params =====
   Send: E9 FF 0D 01 00 02 19 B1 24 E7 99 B7 9B D3 10 82 B6 C8 A9 A9 56
   
   ===== Step 4: Scan Nodes =====
   Send: E9 FF 00
   
   ===== Step 5: Set Broadcast Filter =====
   Send: E9 FF 08 4E AC 57 38 C1 A4
   
   ===== Step 6: Config Node Params =====
   Send: E9 FF 0A AE 24 1C D2 6E BC B0 8E EA B1 B9 C8 EC D1 8A A3 00 00 00 11 22 33 44 02 00
   
   ===== Step 7: Bind Operation =====
   Send: E9 FF 0B 00 00 00 60 96 47 71 73 4F BD 76 E3 B4 05 19 D1 D9 4A 48
   Recv: 09 00 91 B5 01 00 02 00 80 08 FF
   Recv: 09 00 91 B5 01 00 02 00 80 08 FF
   Recv: 03 00 91 8A 02
   Recv: 03 00 91 82 01
   
   ===== All Config Steps Completed. Serial Port Closed =====

3\. Run the following command in the node terminal to enter receive mode.

.. code-block:: shell

   ./serial_test.out /dev/ttyS1 1

4\. Run the following command in the gateway terminal to send ``12345`` to the node.

.. code-block:: shell

   ./n0x002

The node terminal receives ``12345`` and displays the following output.

.. code-block:: text

   root@myzr:/customer/app# ./serial_test.out /dev/ttyS3 1
   Starting send data...finish
   Starting receive data:
   ASCII: 0x7          Character:
   ASCII: 0x0          Character:
   ASCII: 0x93          Character:
   ASCII: 0x0          Character:
   ASCII: 0x31          Character: 1
   ASCII: 0x32          Character: 2
   ASCII: 0x33          Character: 3
   ASCII: 0x34          Character: 4
   ASCII: 0x35          Character: 5

5\. Run the following command in the gateway terminal to enter receive mode.

.. code-block:: shell

   ./serial_test.out /dev/ttyS1 1

6\. Run the following command in the node terminal to send ``12345`` to the gateway.

.. code-block:: shell

   ./a

The gateway terminal receives ``12345`` and displays the following output.

.. code-block:: text

   root@myzr:/customer/app# ./serial_test.out /dev/ttyS3 1
   Starting send data...finish
   Starting receive data:
   ASCII: 0xc          Character:
   
   ASCII: 0x0          Character:
   ASCII: 0x91          Character:
   ASCII: 0x81          Character:
   ASCII: 0x3          Character:
   ASCII: 0x0          Character:
   ASCII: 0x1          Character:
   ASCII: 0x0          Character:
   ASCII: 0x52          Character: R
   ASCII: 0x31          Character: 1
   ASCII: 0x32          Character: 2
   ASCII: 0x33          Character: 3
   ASCII: 0x34          Character: 4
   ASCII: 0x35          Character: 5

7\. If using a standalone module as the node, configure the serial terminal application as shown below.

.. image:: ../../../../image/MYZR-其他/网关/GW510/如果节点用模块的话，请使用串口软件，串口软件配置如下.png
   :alt: 如果节点用模块的话，请使用串口软件，串口软件配置如下.png
   :width: 100%

When the gateway runs ``./n0x002``, the serial terminal receives ``07 00 93 00 31 32 33 34 35``.

To send data from the node to the gateway, use the settings shown above. In the gateway terminal, run ``./serial_test.out /dev/ttyS1 1`` to enter receive mode. Then send ``00 ff 00 01 31 32 33 34 35 36`` from the serial terminal. The gateway receives ``12345``.

LoRa Test
---------

**Test description** — Use two board terminals to send and receive data and verify the connection.

**Interface label** — U51

**System device** — /dev/ttyS1

**Test procedure**

1\. Connect the antenna to U51.

2\. Run the following command to enter the test directory.

.. code-block:: shell

   cd /customer/app/

3\. Run the following commands in both terminals to set the operating mode to M0=1, M1=0.

.. code-block:: text

   TypeScript
   echo 96 > /sys/class/gpio/export
   echo out > /sys/class/gpio/gpio96/direction
   echo 1 > /sys/class/gpio/gpio96/value
   echo 97 > /sys/class/gpio/export
   echo out > /sys/class/gpio/gpio97/direction
   echo 0 > /sys/class/gpio/gpio97/value

4\. Run the following command in terminal 2.

.. code-block:: shell

   ./lora /dev/ttyS1 12345

5\. Terminal 2 displays the following output.

.. code-block:: shell

   Sent: 12345
   Entering receive mode...

6\. Run the following command in terminal 1.

.. code-block:: shell

   ./lora /dev/ttyS1 12345

7\. Check terminal 2 for the following output.

.. code-block:: shell

   Sent: 12345
   Entering receive mode...
   Received: 123456

8\. Stop reception in terminal 2, then run the following command there to send data to terminal 1.

.. code-block:: shell

   ^C (Ctrl+C to stop receiving)
   ./lora /dev/ttyS1 12345

9\. Check terminal 1 for the following output.

.. code-block:: shell

   Sent: 123456
   Entering receive mode...
   Received: 12345

Digital Output (DO) Test
------------------------

**Test description** — Verify digital input and output operation.

**Interface label** — OUT0+, OUT0-

**System device**

**Test procedure**

1\. Refer to the DO test wiring diagram.

.. image:: ../../../../image/MYZR-其他/网关/GW510/DO测试接线图.png
   :alt: DO测试接线图.png
   :width: 100%

**Note** — Set the supply to 3.3 V and the current to 0.1 A. Set overcurrent protection to 0.12 A.

2\. Connect OUT+ to the 3.3 V supply and measure OUT- with an oscilloscope or multimeter. OUT- is low by default. Once OUT+ is connected to the 3.3 V supply, OUT- measures 3 V to 3.3 V. You can also use the commands below to check the pin state.

3\. Run the following commands to drive the output high.

.. code-block:: text

   JavaScript
   echo 126 > /sys/class/gpio/export
   echo out > /sys/class/gpio/gpio126/direction
   echo 1 > /sys/class/gpio/gpio126/value

Measure OUT- with an oscilloscope or multimeter. It should read 3 V to 3.3 V.

You can also check the pin state with the following commands.

.. code-block:: shell

   echo 126 > /sys/class/gpio/export
   echo out > /sys/class/gpio/gpio126/direction
   cat /sys/class/gpio/gpio126/value

The output is ``1``.

4\. Run the following commands to drive the output low.

.. code-block:: text

   JavaScript
   echo 126 > /sys/class/gpio/export
   echo out > /sys/class/gpio/gpio126/direction
   echo 0 > /sys/class/gpio/gpio126/value

Measure OUT- with an oscilloscope or multimeter. It should read 0 V.

You can also check the pin state with the following commands.

.. code-block:: shell

   echo 126 > /sys/class/gpio/export
   echo out > /sys/class/gpio/gpio126/direction
   cat /sys/class/gpio/gpio126/value

The output is ``0``.

Digital Input (DI) Test
-----------------------

**Test description** — Verify digital input and output operation.

**Interface label** — IN0+, IN0-

**System device**

**Test procedure**

1\. Refer to the DI test wiring diagram.

.. image:: ../../../../image/MYZR-其他/网关/GW510/DI测试接线图.png
   :alt: DI测试接线图.png
   :width: 100%

2\. Connect IN0+ to the 3.3 V supply and IN0- to ground.

**Note** — Set the supply to 3.3 V and the current to 0.1 A. Set overcurrent protection to 0.12 A.

3\. With IN0+ connected and the 3.3 V supply switched off, the input reads ``1``.

.. code-block:: shell

   echo 125 > /sys/class/gpio/export
   echo in > /sys/class/gpio/gpio125/direction
   cat /sys/class/gpio/gpio125/value

The output is ``1``.

.. code-block:: shell

   root@myzr:~# cat /sys/class/gpio/gpio125/value
   1

With IN0+ connected to the 3.3 V supply, IN0- grounded, and the supply switched on, the input reads ``0``.

.. code-block:: shell

   echo 125 > /sys/class/gpio/export
   echo in > /sys/class/gpio/gpio125/direction
   cat /sys/class/gpio/gpio125/value

The output is ``0``.

.. code-block:: shell

   root@myzr:~# cat /sys/class/gpio/gpio125/value
   0

Button Test
-----------

.. code-block:: shell

   echo 86 > /sys/class/gpio/export
   echo in > /sys/class/gpio/gpio86/direction
   cat /sys/class/gpio/gpio86/value

The value is ``0`` when the button is released and ``1`` when pressed.

RS485 Temperature and Humidity Sensor — Modbus TCP Passthrough
--------------------------------------------------------------

1\. Use the example wiring diagram below.

.. image:: ../../../../image/MYZR-其他/网关/GW510/接图示例_01.png
   :alt: 接图示例_01.png
   :width: 100%

2\. In the web interface, open **Edit Configuration** and go to the serial port list. Set ``interface`` to ``uart2``. You can use another name if you reference it consistently. Enable the entry and set the serial device path to ``/dev/ttyS6`` or the path for the connected port. Set the reporting target to ``server1`` to match the server list’s ``interface``. Set the data format to ``string`` and save.

.. image:: ../../../../image/MYZR-其他/网关/GW510/打开web4.png
   :alt: 打开web4.png
   :width: 100%

3\. Under **Edit Configuration**, open the device list, select **On-Demand Send/Receive**, and save.

.. image:: ../../../../image/MYZR-其他/网关/GW510/打开web1.png
   :alt: 打开web1.png
   :width: 100%

4\. Open the server list. Set ``interface`` to ``server1`` to match the reporting target in the serial port list. Enable the entry, enter ``ipaddr`` and ``port``, and set ``object`` to ``uart2`` to match the serial port’s ``interface``. Save the changes.

.. image:: ../../../../image/MYZR-其他/网关/GW510/点击服务器列表，interface填写为server1（与串口列表的上报目标一致），选择启用，输入ipaddr,port,object填写为uart2（与串口列表的interface一致），然后点击保存.png
   :alt: 点击服务器列表，interface填写为server1（与串口列表的上报目标一致），选择启用，输入ipaddr,port,object填写为uart2（与串口列表的interface一致），然后点击保存.png
   :width: 100%

5\. Check the MQTT list for entries that use the same serial port. To prevent a conflict, disable any such entry. In the example below, the target is also ``uart2``. Set its status to **Disabled** and save.

.. image:: ../../../../image/MYZR-其他/网关/GW510/点击mqtt列表，查看是否有串口冲突使用，如有需关闭，如下图所示，目标也是uart2，所以status选择为禁用即可，点击保存.png
   :alt: 点击mqtt列表，查看是否有串口冲突使用，如有需关闭，如下图所示，目标也是uart2，所以status选择为禁用即可，点击保存.png
   :width: 100%

6\. After saving the changes, click **Restart miot**. A confirmation message indicates that miot restarted and the configuration is active.

.. image:: ../../../../image/MYZR-其他/网关/GW510/做好以上修改并保存后，点击重启miot按钮，显⽰miot已重启，配置已⽣效_01.png
   :alt: 做好以上修改并保存后，点击重启miot按钮，显⽰miot已重启，配置已⽣效_01.png
   :width: 100%

7\. Open the network debugging tool and select **TCP Server**. Enter the local host address and port used in the server list. Set both send and receive formats to **HEX**, then send an RS485 device command from the send pane. The response appears in the receive pane.

.. image:: ../../../../image/MYZR-其他/网关/GW510/1121.png
   :alt: 1121.png
   :width: 100%

RS485 Temperature and Humidity Sensor — Modbus RTU-to-MQTT Passthrough
----------------------------------------------------------------------

1\. Use the example wiring diagram below.

.. image:: ../../../../image/MYZR-其他/网关/GW510/接图示例_02.png
   :alt: 接图示例_02.png
   :width: 100%

2\. In the web interface, open **Edit Configuration** and go to the serial port list. Set ``interface`` to ``uart2``. You can use another name if you reference it consistently. Enable the entry and set the serial device path to ``/dev/ttyS6`` or the path for the connected port. Set the reporting target to ``mqtt1`` to match the MQTT list’s ``interface``. Set the data format to ``string`` and save.

.. image:: ../../../../image/MYZR-其他/网关/GW510/打开web2.png
   :alt: 打开web2.png
   :width: 100%

3\. Under **Edit Configuration**, open the device list, select **On-Demand Send/Receive**, and save.

.. image:: ../../../../image/MYZR-其他/网关/GW510/打开web1.png
   :alt: 打开web1.png
   :width: 100%

4\. Check whether any active server entry uses ``uart2``. Disable any such entry and save to prevent a conflict.

.. image:: ../../../../image/MYZR-其他/网关/GW510/查看服务器列表是否有uart2同时使用，如有请禁用，点击保存，防止冲突.png
   :alt: 查看服务器列表是否有uart2同时使用，如有请禁用，点击保存，防止冲突.png
   :width: 100%

5\. Open the MQTT list and set ``interface`` to ``mqtt1`` to match the reporting target for ``uart2``. Enable the entry, then enter the MQTT broker address, port, ``clientid``, ``usrname``, ``password``, and the uplink and downlink topics. Set the downlink target to ``uart2`` to match the serial port’s ``interface``, select raw binary forwarding as the data format, and save.

.. image:: ../../../../image/MYZR-其他/网关/GW510/gw510-mqtt-setup.png
   :alt: GW510 MQTT configuration example
   :width: 100%

6\. After saving the changes, click **Restart miot**. A confirmation message indicates that miot restarted and the configuration is active.

.. image:: ../../../../image/MYZR-其他/网关/GW510/做好以上修改并保存后，点击重启miot按钮，显⽰miot已重启，配置已⽣效_02.png
   :alt: 做好以上修改并保存后，点击重启miot按钮，显⽰miot已重启，配置已⽣效_02.png
   :width: 100%

7\. Open MQTTX and connect using the ``clientid``, ``usrname``, and ``password`` from the MQTT list. Subscribe to the uplink topic and publish a command to the downlink topic. The response appears on the uplink topic.

.. image:: ../../../../image/MYZR-其他/网关/GW510/打开mqttx软件，根据MQTT列表的clientid，usrname,password,上报，下发订阅主题，然后下发指令就可以看到应答数据.png
   :alt: 打开mqttx软件，根据MQTT列表的clientid，usrname,password,上报，下发订阅主题，然后下发指令就可以看到应答数据.png
   :width: 100%
