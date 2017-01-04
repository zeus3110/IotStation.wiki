# What's?
RaspberryPi3上で動作するAndroidThingsのテストアプリです。
接続したセンサから気温、湿度、気圧、明るさ、UV強度、CO2濃度を読み取って10分おきにツイートします。

# hardware
- RaspberryPi 3
- microSD 16GB
- DC power source (5V 2A)
- sensor module
  - BME280(temperature, humidity, pressure)
    - [Akizuki](http://akizukidenshi.com/catalog/g/gK-09421/)
  - TSL2561(brightness)
    - [adafruit](http://akizukidenshi.com/catalog/g/gM-08219/)
  - VEML6080(UV intensity)
    - [adafruit](https://www.switch-science.com/catalog/2748/)
  - MH-Z19(CO2)
    - [AliExpress](https://ja.aliexpress.com/wholesale?catId=0&initiative_id=SB_20170104022338&SearchText=MH-Z19)
- breadboard and wire
- electrical parts
  - resistor(10kohm)
  - capacitor(1000pF)
  - tactical switch

CO2センサは2000円程度と高額なうえ日本の店では購入できなさそう。CO2センサはなくても本サンプルプログラムはとりあえず動作しますが、当然のことながら読み出されるCO2濃度値はでたらめなものになります。<br>
その他センサ3種については本サンプルプログラムを動かすうえで必要になります。<br>
ボタンは10分ごとのタイマーとは別に押されたらセンサから値を読んでツイートするデバッグ用に用意しています。

#その他必要な対応
- Twitter開発者用のComsumerKey, ComsumerSecret, AccessToken, AccessTokenSecret取得
- RaspberryPi3にAndroidThingsの[セットアップ](https://developer.android.com/things/hardware/raspberrypi.html)

# 回路図
KiCADプロジェクト<br>
https://github.com/zeus3110/IoTStationSchematic
<br>
閲覧用PDF<br>
https://github.com/zeus3110/IoTStationSchematic/blob/master/iot_gadget_cpu.pdf
<p>
秋月製のBME280センサモジュールを使用する場合はブレッドボード上に組み立てる前にモジュール内のジャンパを接続してI2Cバスで接続できるようにする必要があります。<br>
TSL2561のAddrピンはGNDに接続してI2Cのスレーブアドレスは0x29にします。未接続の場合のスレーブアドレスは0x39となり紫外線センサVEML6070と重複してしまいます。<br>

![board1](https://cloud.githubusercontent.com/assets/18568778/21640422/d76b9662-d2b8-11e6-8fab-716063a5afe4.jpg)

# 接続構成の解説
## ポート
CO2センサMH-Z19以外のセンサはI2Cで接続しています。<br>
CO2センサMH-Z19についてはPWMまたはUARTで値を読むことができますが、RaspberryPi3のUARTを温存するために今回はセンサのPWM出力をRaspberryPiのGPIOポートに接続してパルス幅を測ることで値を読んでいます。
## 電源
CO2センサMH-Z19以外のセンサの電源3.3VはRaspberryPi3ボード上で生成した3.3Vを使用していますが、今後センサやその他回路を増やす場合は別途独立して3.3V電源を用意すべきでしょう。
