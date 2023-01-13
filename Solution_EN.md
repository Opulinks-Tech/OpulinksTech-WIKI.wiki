[繁體中文](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/Solution)  |  [English](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/Solution_EN)  

[![home_button](https://github.com/patty-kuo/WIKI_test/blob/master/home_en.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/Home_EN)  [![product_button](https://github.com/patty-kuo/WIKI_test/blob/master/products_en.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/product_EN)  [![SDK_button](https://github.com/patty-kuo/WIKI_test/blob/master/SDK_en.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/SDK_EN)  [![HDK_button](https://github.com/patty-kuo/WIKI_test/blob/master/HDK_en.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/HDK_EN) 
 [![doc_button](https://github.com/patty-kuo/WIKI_test/blob/master/docu_en.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/Documents_EN)  [![sol_en_button](https://github.com/patty-kuo/WIKI_test/blob/master/sol_en.png)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/Solution_EN) [![demo&ref_button](https://github.com/patty-kuo/WIKI_test/blob/master/ref_en.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/reference_demo_EN)  [![tools_button](https://github.com/patty-kuo/WIKI_test/blob/master/tool_en.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/tools_EN)  [![video_button](https://github.com/patty-kuo/WIKI_test/blob/master/video_button_en.png)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/Product_Video_EN)   

# Opulinks QuickDEV Framework

|  **Type**                                          | **Link**              | **Apply to**            | 
| ---------------------------------------------------| ---------------------|---------------------|
| Source link|https://github.com/Opulinks-Tech/QuickDev-Framework |![OPL1600](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL1600%20icon_3.4.png) ![OPL1800](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL1800%20icon_3.4.png) ![OPL2500](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL2500%20icon_3.4.png)  |
| User guide | https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/ |![OPL1600](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL1600%20icon_3.4.png) ![OPL1800](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL1800%20icon_3.4.png) ![OPL2500](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL2500%20icon_3.4.png)  |

## Introduction
QuickDev framework is designed to provide enhanced SDK middleware and product ready application reference codes to help developer for fast development.  For Opulinks OPL2500 and after series, IoT product development should apply QuickDEV framework.

Below diagram is the whole Opulinks provided software architecture combined with QuickDev framework and Opulinks Tritium SDK.

![image](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/qd_fwk_arch.png)

## Advantage

* To provide an easy entry to develop IoT application.
* To provide application reference modules consist of complete IoT application functions.
* To provide enhanced Opulinks SDK middleware.
* Modelized architecture, fulfills different vendor requirement.
* To provide easy configuration mechanism to config different kind of applications and different modules.
* To provide cloud template to adapt public/private cloud.
* To provide practical usage examples to facilitate developing.

## Examples
### Seamless BLE Assisted WiFi AP Config
* [Example demonstration](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/examples/qd_app_example.html#qd-app)
* [Architecture description](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/application-guide/wifi_provision_via_ble.html)
* [Source code](https://github.com/Opulinks-Tech/QuickDev-Framework/tree/main/examples/start_up/qd_app)
* [[Download] OPL2500 QuickDEV applicaiton use Andriod source code](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/BLE_Config_AP/opulinks_iot_app_src.7z)
* [[Download] OPL2500 QuickDEV applicaiton use IOS source code](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/BLE_Config_AP/opulinks_iot_ios_app_src.zip)
* [[Download] OPL2500 QuickDEV applicaiton use WeChat source code](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/BLE_Config_AP/OBWappforWechatminiprogram.7z)

### Over The Air firmware update (OTA)
* [Example demonstration](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/examples/ota_example.html#http-ota)
* [Architecture description](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/application-guide/ota.html#ota-via-wi-fi)
* [Source code](https://github.com/Opulinks-Tech/QuickDev-Framework/tree/main/examples/ota/http_ota)

### Power mode and measure the consumption
* [Configure the power mode](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/application-guide/pwr_measure.html#power-mode)
* [Consumption measure base on TCP example](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/application-guide/pwr_measure.html#measuring-current-consumption)

### Private/Public cloud protocol
* [Cloud Template architecture description](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/application-guide/cloud.html)
* [MQTT example demonstration](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/examples/cloud_example.html#mqtt-demo)
* [MQTT example source code](https://github.com/Opulinks-Tech/QuickDev-Framework/tree/main/examples/cloud/mqtt_demo)
* [TCP example demonstration](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/examples/cloud_example.html#tcp-demo)
* [TCP example source code](https://github.com/Opulinks-Tech/QuickDev-Framework/tree/main/examples/cloud/tcp_demo)

# Legacy IoT Solution (OPL1000/OPL1200 series)

| **Link**                                           | **Application**              | 
| ---------------------------------------------------| ---------------------|
| https://github.com/Opulinks-Tech/OPL1000A2-Iot-Solution |![opl1000](https://github.com/patty-kuo/WIKI_test/blob/master/OPL1000_icon2.png) ![opl1200](https://github.com/patty-kuo/WIKI_test/blob/master/OPL1200_icon2.png) |  
---  
## Seamless BLE Assisted WiFi AP Config
 * [OPL1000 BLE_config_AP demo](https://github.com/Opulinks-Tech/OPL1000A2-SDK/tree/master/Demo/BLE_Config_AP)
 * [OPL1000 BLE_config_AP source code](https://github.com/Opulinks-Tech/OPL1000A2-SDK/tree/master/SDK/APS_PATCH/examples/system/blewifi) 
 * [[Download] OPL1000 BLE config AP use Andriod source code](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/BLE_Config_AP/opulinks_iot_app_src.7z)
 * [[Download] OPL1000 BLE config AP use IOS source code](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/BLE_Config_AP/opulinks_iot_ios_app_src.zip)
 * [[Download] OPL1000 BLE config AP use WeChat source code](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/BLE_Config_AP/OBWappforWechatminiprogram.7z)  
---