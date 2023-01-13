[繁體中文](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/Solution)  |  [English](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/Solution_EN)  

[![home_button](https://github.com/patty-kuo/WIKI_test/blob/master/home_button2.png)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki)  [![product_button](https://github.com/patty-kuo/WIKI_test/blob/master/product_button2.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/product)  [![SDK_button](https://github.com/patty-kuo/WIKI_test/blob/master/SDK2.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/SDK)  [![HDK_button](https://github.com/patty-kuo/WIKI_test/blob/master/HDK.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/HDK)  [![doc_button](https://github.com/patty-kuo/WIKI_test/blob/master/doccument_button2.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/Documents)  [![sol_button](https://github.com/patty-kuo/WIKI_test/blob/master/sol.png)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/Solution)  [![demo&ref_button](https://github.com/patty-kuo/WIKI_test/blob/master/ref_button.png)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/reference_demo)  [![tool_button](https://github.com/patty-kuo/WIKI_test/blob/master/tool_button2.PNG)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/tools) [![video_button](https://github.com/patty-kuo/WIKI_test/blob/master/video_button.png)](https://github.com/Opulinks-Tech/OpulinksTech-WIKI/wiki/Product_Video)    

# Opulinks 快速開發框架包解決方案
|                                            | **連結**              | **適用**            | 
| ---------------------------------------------------| ---------------------|---------------------|
| 原始程式碼 | https://github.com/Opulinks-Tech/QuickDev-Framework |![OPL1600](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL1600%20icon_3.4.png) ![OPL1800](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL1800%20icon_3.4.png) ![OPL2500](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL2500%20icon_3.4.png)  |
| 使用者指南 | https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/ |![OPL1600](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL1600%20icon_3.4.png) ![OPL1800](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL1800%20icon_3.4.png) ![OPL2500](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/OPL2500%20icon_3.4.png)  |
  

## 簡介
QuickDEV軟體框架(QuickDEV framework)於SDK之上提供了增強型的中介層軟體，以及可產品化的應用層參考代碼，用於協助產品專案的快速開發。Opulinks OPL2500及後續系列晶片，將全面使用QuickDEV framework於開發產品。

下圖為Opulinks的軟體架構，其中包含QuickDEV軟體框架以及Opulinks軟體開發包(Tritium SDK)。

 
![image](https://github.com/NetlinkPmTeam/WIKI_test/blob/master/qd_fwk_arch.png)

## 優勢
* 提供開發者開發IoT應用上快速簡易的進入點
* 提供完整IoT產品應用功能參考模組
* 提供軟體開發包(SDK)之上的增強型的中介層軟體
* 模組化的設計架構，滿足不同需求的IoT開發廠商
* 針對不同的應用提供簡易的配置機制
* 提供IoT雲框架，便於開發者界接公有雲或私有雲
* 提供IoT實用範例，説明開發者快速開發

## 工程示例
### 藍牙配網
* [範例演示文件](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/examples/qd_app_example.html#qd-app)
* [工程架構說明文件](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/application-guide/wifi_provision_via_ble.html)
* [工程源碼](https://github.com/Opulinks-Tech/QuickDev-Framework/tree/main/examples/start_up/qd_app)
* [[下載] OPL2500藍牙配網Andriod應用程式源碼](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/BLE_Config_AP/opulinks_iot_app_src.7z)
* [[下載] OPL2500藍牙配網IOS應用程式源碼](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/BLE_Config_AP/opulinks_iot_ios_app_src.zip)
* [[下載] OPL2500藍牙配網微信小程式源碼](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/BLE_Config_AP/OBWappforWechatminiprogram.7z)

### 空中固件更新
* [範例演示文件](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/examples/ota_example.html#http-ota)
* [工程架構說明文件](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/application-guide/ota.html#ota-via-wi-fi)
* [工程源碼](https://github.com/Opulinks-Tech/QuickDev-Framework/tree/main/examples/ota/http_ota)

### 低功耗模式設置與功耗量測
* [低功耗模式設置方式文件](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/application-guide/pwr_measure.html#power-mode)
* [基於TCP協議量測功耗](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/application-guide/pwr_measure.html#measuring-current-consumption)

### 私有雲/公有雲導入
* [Cloud Template架構說明文件](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/application-guide/cloud.html)
* [MQTT協定範例演示文件](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/examples/cloud_example.html#mqtt-demo)
* [MQTT協定工程源碼](https://github.com/Opulinks-Tech/QuickDev-Framework/tree/main/examples/cloud/mqtt_demo)
* [TCP協定範例演示文件](https://opulinks-tech.github.io/QuickDev-Framework-User-Guide/examples/cloud_example.html#tcp-demo)
* [TCP協定工程源碼](https://github.com/Opulinks-Tech/QuickDev-Framework/tree/main/examples/cloud/tcp_demo)

# 傳統IoT解決方案 (OPL1000/ OPL1200系列產品)

| **連結**                                           | **適用**              | 
| ---------------------------------------------------| ---------------------|
| https://github.com/Opulinks-Tech/OPL1000A2-Iot-Solution |![opl1000](https://github.com/patty-kuo/WIKI_test/blob/master/OPL1000_icon2.png) ![opl1200](https://github.com/patty-kuo/WIKI_test/blob/master/OPL1200_icon2.png) |
  

## OPL1000系列藍牙配網  
> 演示如何利用手機APP來控制OPL1000，經由藍芽完整的連接WIFI AP
 * [OPL1000藍牙配網工程演示](https://github.com/Opulinks-Tech/OPL1000A2-SDK/tree/master/Demo/BLE_Config_AP)
 * [OPL1000藍牙配網範例源碼](https://github.com/Opulinks-Tech/OPL1000A2-Iot-Solution/tree/master/Example/blewifi) 
 * [[下載] OPL1000藍牙配網Andriod應用程式源碼](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/BLE_Config_AP/opulinks_iot_app_src.7z)
 * [[下載] OPL1000藍牙配網IOS應用程式源碼](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/BLE_Config_AP/opulinks_iot_ios_app_src.zip)
 * [[下載] OPL1000藍牙配網微信小程式源碼](https://github.com/Opulinks-Tech/OPL1000A2-SDK/raw/master/Demo/BLE_Config_AP/OBWappforWechatminiprogram.7z)  
---  
