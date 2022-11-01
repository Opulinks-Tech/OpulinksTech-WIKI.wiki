[中文](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/Solution)  |  [English](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/Solution_EN)  

[![home_button](https://github.com/patty-kuo/WIKI_test/blob/master/home_button2.png)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki)  [![product_button](https://github.com/patty-kuo/WIKI_test/blob/master/product_button2.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/product)  [![SDK_button](https://github.com/patty-kuo/WIKI_test/blob/master/SDK2.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/SDK)  [![HDK_button](https://github.com/patty-kuo/WIKI_test/blob/master/HDK.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/HDK)  [![doc_button](https://github.com/patty-kuo/WIKI_test/blob/master/doccument_button2.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/Documents)  [![sol_button](https://github.com/patty-kuo/WIKI_test/blob/master/sol.png)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/Solution)  [![demo&ref_button](https://github.com/patty-kuo/WIKI_test/blob/master/ref_button.png)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/reference_demo)  [![tool_button](https://github.com/patty-kuo/WIKI_test/blob/master/tool_button2.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/tools) [![video_button](https://github.com/patty-kuo/WIKI_test/blob/master/video_button.png)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/Product_Video)    

# Opulinks 快速开发框架包解决方案
|                                            | **链接**              | **适用**            | 
| ---------------------------------------------------| ---------------------|---------------------|
| 源代码 | https://github.com/Opulinks-Tech/QuickDev-Framework |![OPL1600](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL1600%20icon_3.4.png) ![OPL1800](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL1800%20icon_3.4.png) ![OPL2500](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL2500%20icon_3.4.png)  |
| 用户指南 | https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/ |![OPL1600](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL1600%20icon_3.4.png) ![OPL1800](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL1800%20icon_3.4.png) ![OPL2500](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL2500%20icon_3.4.png)  |
  

## 简介
QuickDEV软件框架(QuickDEV framework)于SDK之上提供了增强型的中介层软件，以及可产品化的应用层参考代码，用于协助产品项目的快速开发。Opulinks OPL2500及后续系列芯片，将全面使用QuickDEV framework于开发产品。

下图为Opulinks的软件架构，其中包含QuickDEV软件框架以及Opulinks软件开发包(Tritium SDK)。

 
![image](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/qd_fwk_arch.png)

## 优势
* 提供开发者开发IoT应用上快速简易的进入点
* 提供完整IoT产品应用功能参考模块
* 提供软件开发包(SDK)之上的增强型的中介层软件
* 模块化的设计架构，满足不同需求的IoT开发厂商
* 针对不同的应用提供简易的配置机制
* 提供IoT云框架，便于开发者界接公有云或私有云
* 提供IoT实用范例，帮助开发者快速开发

## 工程示例
### 蓝牙配网
* [范例演示文件](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/examples/qd_app_example.html#qd-app)
* [工程架构说明文件](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/application-guide/wifi_provision_via_ble.html)
* [工程源码](https://github.com/Opulinks-Tech/QuickDev-Framework/tree/main/examples/start_up/qd_app)
* [[下载] OPL2500蓝牙配网Andriod应用程序源码](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/BLE_Config_AP/opulinks_iot_app_src.7z)
* [[下载] OPL2500蓝牙配网IOS应用程序源码](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/BLE_Config_AP/opulinks_iot_ios_app_src.zip)
* [[下载] OPL2500蓝牙配网微信小程序源码](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/BLE_Config_AP/OBWappforWechatminiprogram.7z)

### 空中固件更新
* [范例演示文件](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/examples/ota_example.html#http-ota)
* [工程架构说明文件](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/application-guide/ota.html#ota-via-wi-fi)
* [工程源码](https://github.com/Opulinks-Tech/QuickDev-Framework/tree/main/examples/ota/http_ota)

### 低功耗模式设置与功耗量测
* [低功耗模式设置方式文件](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/application-guide/pwr_measure.html#power-mode)
* [基于TCP协议量测功耗](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/application-guide/pwr_measure.html#measuring-current-consumption)

### 私有云/公有云导入
* [Cloud Template架构说明文件](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/application-guide/cloud.html)
* [MQTT协议范例演示文件](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/examples/cloud_example.html#mqtt-demo)
* [MQTT协议工程源码](https://github.com/Opulinks-Tech/QuickDev-Framework/tree/main/examples/cloud/mqtt_demo)
* [TCP协议范例演示文件](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/examples/cloud_example.html#tcp-demo)
* [TCP协议工程源码](https://github.com/Opulinks-Tech/QuickDev-Framework/tree/main/examples/cloud/tcp_demo)

# 傳統IoT解決方案 (OPL1000/ OPL1200系列產品)

| **链接**                                           | **适用**              | 
| ---------------------------------------------------| ---------------------|
| https://github.com/Opulinks-Tech/OPL1000A2-Iot-Solution |![opl1000](https://github.com/patty-kuo/WIKI_test/blob/master/OPL1000_icon2.png) ![opl1200](https://github.com/patty-kuo/WIKI_test/blob/master/OPL1200_icon2.png) |
  

## OPL1000系列蓝牙配网  
> 演示如何利用手机APP来控制OPL1000，经由蓝芽完整的连接WIFI AP
 * [OPL1000蓝牙配网工程演示](https://github.com/Opulinks-Tech/OPL1000A2-SDK/tree/master/Demo/BLE_Config_AP)
 * [OPL1000蓝牙配网范例源码](https://github.com/Opulinks-Tech/OPL1000A2-Iot-Solution/tree/master/Example/blewifi) 
 * [[下载] OPL1000蓝牙配网Andriod应用程序源码](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/BLE_Config_AP/opulinks_iot_app_src.7z)
 * [[下载] OPL1000蓝牙配网IOS应用程序源码](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/BLE_Config_AP/opulinks_iot_ios_app_src.zip)
 * [[下载] OPL1000蓝牙配网微信小程序源码](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/BLE_Config_AP/OBWappforWechatminiprogram.7z)  
---  
