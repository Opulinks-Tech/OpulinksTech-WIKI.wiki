![avatar](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/blob/master/opulinks_logo.png)    
[中文](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/SDK)  |  [English](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/SDK_EN)  

[![home_button](https://github.com/patty-kuo/WIKI_test/blob/master/home_button2.png)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki)  [![product_button](https://github.com/patty-kuo/WIKI_test/blob/master/product_button2.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/product)  [![SDK_button](https://github.com/patty-kuo/WIKI_test/blob/master/SDK2.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/SDK)  [![HDK_button](https://github.com/patty-kuo/WIKI_test/blob/master/HDK.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/HDK)  [![doc_button](https://github.com/patty-kuo/WIKI_test/blob/master/doccument_button2.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/Documents)   [![sol_button](https://github.com/patty-kuo/WIKI_test/blob/master/sol.png)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/Solution)  [![demo&ref_button](https://github.com/patty-kuo/WIKI_test/blob/master/ref_button.png)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/reference_demo)  [![tool_button](https://github.com/patty-kuo/WIKI_test/blob/master/tool_button2.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/tools)  [![video_button](https://github.com/patty-kuo/WIKI_test/blob/master/video_button.png)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/Product_Video) 
   
  
[ :point_right: **SDK目录链接**](https://github.com/Opulinks-Tech/OPL1000A2-SDK)   
    
    
| **下载链接**                                         | 版本 | 釋出日期 |**适用**              | 
| ---------------------------------------------------| :-----:| :------:|---------------|
| [**[[下载点](https://github.com/Opulinks-Tech/OPL2500A0-SDK)]**] | MP 001.005 | 2022/09 | ![OPL2500](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL2500%20icon_3.4.png) |
| [**[[下载点](https://github.com/Opulinks-Tech/OPL1000A2-SDK)]**] | MP 021.004 | 2022/03/29 | ![OPL1000](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL1000_icon2.png) ![OPL1200](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL1200%20icon_3.2.png) |
| [**[[下载点](https://github.com/Opulinks-Tech/OPL1000A3-SDK)]**] | MP 004 | 2022/09/06 | ![OPL1600](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL1600%20icon_3.4.png) ![OPL1800](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL1800%20icon_3.4.png) |  

## OPL1000 SDK示例工程演示
**OPL1000电流测量**  
> 为用户提供一种工具，可在与AP保持连接的同时测量OPL1000功耗
 * [OPL1000电流测量工程演示](https://github.com/Opulinks-Tech/OPL1000A2-SDK/tree/master/Demo/current_measure)
 * [OPL1000电流测量工程源码](https://github.com/Opulinks-Tech/OPL1000A2-SDK/tree/master/SDK/APS_PATCH/examples/wifi/wpa2_station) 
 * [[文檔] OPL1000电流测量操作说明](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/current_measure/OPL1000-Demo-low-power-current-measure-guide.pdf)  

**OPL1000扩展M3 RAM空间**  
> 演示如何使用M3共享内存来扩展M3 MCU可用RAM的大小以供应用程序使用
 * [OPL1000扩展M3 RAM空间工程演示](https://github.com/Opulinks-Tech/OPL1000A2-SDK/tree/master/Demo/Expand_M3_RAM)
 * [OPL1000扩展M3 RAM空间工程源码](https://github.com/Opulinks-Tech/OPL1000A2-SDK/tree/master/Demo/Expand_M3_RAM/src) 
 * [OPL1000扩展M3 RAM空间原理说明](https://github.com/Opulinks-Tech/OPL1000A2-SDK/tree/master/Demo/Expand_M3_RAM/README.md) 
 * [[下载] OPL1000扩展M3 RAM空间工程专用固件下载工具](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/Expand_M3_RAM/download_RELEASE.exe)  

**OPL1000基于iperf测量WIFI带宽**  
> 演示如何使用OPL1000内部iperf函数评估WIFI通信带宽
 * [OPL1000基于iperf测量WIFI带宽演示](https://github.com/Opulinks-Tech/OPL1000A2-SDK/tree/master/Demo/iperf)
 * [OPL1000基于iperf测量WIFI带宽工程源码](https://github.com/Opulinks-Tech/OPL1000A2-SDK/tree/master/SDK/APS_PATCH/examples/wifi/iperf) 
 * [[文檔] iperf网络性能测试工具](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/iperf/OPL1000-Iperf-Measurement-Guide.pdf)  

**OPL1000局域网MQTT**  
> 演示如何在局域网（LAN）中建立专用MQTT服务
 * [OPL1000局域网MQTT应用演示](https://github.com/Opulinks-Tech/OPL1000A2-SDK/tree/master/Demo/MQTT)
 * [OPL1000局域网MQTT工程源码](https://github.com/Opulinks-Tech/OPL1000A2-SDK/tree/master/SDK/APS_PATCH/examples/protocols/mqtt) 
 * [[文檔] OPL1000局域网MQTT应用操作说明](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/MQTT/OPL1000-Demo-MQTT-guide.pdf)  

**OPL1000 通过局域网WIFI空中升级固件** 
> 演示如何在PC上设置TCP服务器并透过WIFI完成OTA
 * [OPL1000 通过局域网WIFI空中升级固件工程演示](https://github.com/Opulinks-Tech/OPL1000A2-SDK/tree/master/Demo/OTA_WIFI)
 * [OPL1000通过局域网WIFI空中升级固件工程源码](https://github.com/Opulinks-Tech/OPL1000A2-SDK/tree/master/SDK/APS_PATCH/examples/system/ota_wifi) 
 * [[文檔] OPL1000通过局域网WIFI空中升级固件操作说明](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/OTA_WIFI/OPL1000-Demo-ota-wifi-guide.pdf)  

**OPL1000 TCP客户端通信**  
> 演示OPL1000（TCP客户端）和TCP服务器端之间的TCP数据通信，在启用OPL1000智能睡眠工作模式时
 * [OPL1000 TCP客户端通信演示](https://github.com/Opulinks-Tech/OPL1000A2-SDK/tree/master/Demo/TCP_Client)
 * [OPL1000 TCP客户端通信工程源码](https://github.com/Opulinks-Tech/OPL1000A2-SDK/tree/master/SDK/APS_PATCH/examples/system/blewifi) 
 * [[文檔] OPL1000-TCP客户端基于蓝芽配网说明文檔](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/TCP_Client/OPL1000-tcp-client-blewifi-guide_UG1-08-1.pdf)
  
---