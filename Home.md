# 何これ？
RaspberryPi3上で動作するAndroidThingsのテストアプリです。
接続したセンサから気温、湿度、気圧、明るさ、UV強度、CO2濃度を読み取って10分おきにツイートします。

# 必要なハードウェア
- RaspberryPi 3
- microSD 16GB以上
- DC電源 (5V 2A)
- センサモジュール
  - BME280(気温、湿度、気圧)
    - [秋月製](http://akizukidenshi.com/catalog/g/gK-09421/)
  - TSL2561(明るさ)
    - [adafruit製](http://akizukidenshi.com/catalog/g/gM-08219/)
  - VEML6080(UV-紫外線強度)
    - [adafruit製](https://www.switch-science.com/catalog/2748/)
  - MH-Z19(CO2濃度)
    - [adafruit製](https://www.switch-science.com/catalog/2748/)