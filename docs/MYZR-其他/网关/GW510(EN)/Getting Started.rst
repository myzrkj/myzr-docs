.. raw:: html

   <style>
   h1 {
       color: #4CAF50;
   }
   </style>


Getting Started
===============

Access Methods
--------------

.. image:: ../../../../image/MYZR-其他/网关/GW510/访问⽅式.jpeg
   :alt: 访问⽅式.jpeg
   :width: 100%

Power Supply — Use 12 V Only. Do Not Connect a 24 V Supply.
-----------------------------------------------------------

.. image:: ../../../../image/MYZR-其他/网关/GW510/电源：目前只支持12V，请勿接24V接口.jpeg
   :alt: 电源：目前只支持12V，请勿接24V接口.jpeg
   :width: 100%

Network Interfaces
~~~~~~~~~~~~~~~~~~

ETH1 and WLAN0 — WAN with DHCP (both interfaces obtain IP addresses automatically).

BR0(ETH2) -- LAN:192.168.9.1

BR0(WLAN1) -- LAN:192.168.9.2

Wired Access
~~~~~~~~~~~~

Connect the computer to the board with an Ethernet cable. ETH1 obtains its IP address automatically. For direct access, use ETH2, the port near the LEDs, which has the static IP address 192.168.9.1. Configure the computer with an IP address in the same subnet, such as 192.168.9.3. Check the network connection and open 192.168.9.1 in a browser. After powering on the board, allow about 30 seconds for it to start.

Wi-Fi Access
~~~~~~~~~~~~

If the board has a Wi-Fi module, WLAN1 acts as an access point. Connect your computer to the network named wg-ssd2351-XXXXXX with the password 87654321, then open 192.168.9.1 in a browser. You can also configure WLAN0 for internet access from the web interface.

Board Web Interface
-------------------

Open the web interface to view the information shown below.

.. image:: ../../../../image/MYZR-其他/网关/GW510/进入网页可看到相关内容.png
   :alt: 进入网页可看到相关内容.png
   :width: 100%

SSH over Ethernet
~~~~~~~~~~~~~~~~~

For initial access, connect ETH2 to your computer with an Ethernet cable. Open a terminal application such as Xshell and run ``ssh root@192.168.9.1``. No password is required.
