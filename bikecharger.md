# Charge your electric bicycles during off-peak hours

At home we have two electric bicycles that come with beefy charging power bricks:

* [TotGuard Electric Mountain Bike](https://www.amazon.com/gp/product/B09CZ6PT42)
  
  ![totguard charger](totguard-charger-on.jpeg)
* [Jetson Haze Folding Electric Bike](https://ridejetson.com/products/haze-folding-electric-bike-remanufactured)
  
  ![jetson charger](jetson-charger-done.jpeg)

## Our usage pattern

* We ride our bikes a couple of times a week
  * We rarely ride more than once a day
* We have a dedicated spot in the garage for the bikes
  * Chargers are set up next to the bikes

The chargers are connected to a [power cord extension and splitter](https://www.amazon.com/gp/product/B00FRODUR4). We will see the combined power consumption of both chargers, and that is ok for our purposes. 

## What we want

We want to "set it and forget it": we park the bike and plug it in then return to a charged bike the next day. We want the chargers shut off when reasonably charged. We want to charge during off-peak hours when power is cheaper.

## What we don't want

We don't want to have to remember to plug in the bikes during off-peak hours. We don't want to do anything beyond plugging the charger into the bike.

## Adding an EZPlug+

I have multiple [EZPlug+](https://www.th3dstudio.com/product/ezplug-open-source-wifi-smart-plug/) smartplugs. They are simple, work well and support MQTT. Here's a connection diagram:

![Connection diagram](bike-plug-diagram-3x.png)

[Connection diagram](bike-plug-diagram-3x.png)

On a Raspberry Pi 4B, I have the following components running:

* [mosquitto](https://mosquitto.org/): a simple and lightweight MQTT broker
* [mqtt2prometheus](https://github.com/hikhvar/mqtt2prometheus): exporter that translates MQTT topics to Prometheus metrics. Prometheus scrapes this service for metrics.
* [prometheus](https://prometheus.io/docs/introduction/overview/): monitoring and alerting toolkit for time series data. Grafana displays data from this service.
* [grafana](https://grafana.com/): visualization tool for time series data from Prometheus. We use it for pretty graphs.
* [tasmotaminder](https://github.com/fernandosanchezjr/tasmotaminder): manager for Tasmota smart plugs connected to an MQTT broker, made by the author of this wiki. :D

I have several smart plugs, but for the sake of this example we will focus on `bike-plug`, which is already on the same network as the Raspberry Pi, and is connected to the MQTT broker. From the EZPlug+ console we can see messages like:

```
16:37:19.942 MQT: tele/EZPlug_6E6729/SENSOR = {"Time":"2024-04-24T16:37:19","ENERGY":{"TotalStartTime":"2023-08-22T01:40:13","Total":9.686,"Yesterday":0.008,"Today":0.200,"Period": 0,"Power":10,"ApparentPower":19,"ReactivePower":16,"Factor":0.53,"Voltage":129,"Current":0.146}}
16:42:19.909 MQT: tele/EZPlug_6E6729/STATE = {"Time":"2024-04-24T16:42:19","Uptime":"52T13:56:19","UptimeSec":4542979,"Heap":30,"SleepMode":"Dynamic","Sleep":50,"LoadAvg":19,"MqttCount":105,"POWER1":"ON","Wifi":{"AP":1,"SSId":"SOME-WIFI","BSSId":"DE:AD:BE:EF:FA:DD","Channel":1,"Mode":"11n","RSSI":82,"Signal":-59,"LinkCount":88,"Downtime":"0T00:08:08"}}
16:42:19.917 MQT: tele/EZPlug_6E6729/SENSOR = {"Time":"2024-04-24T16:42:19","ENERGY":{"TotalStartTime":"2023-08-22T01:40:13","Total":9.687,"Yesterday":0.008,"Today":0.201,"Period": 1,"Power": 9,"ApparentPower":17,"ReactivePower":14,"Factor":0.51,"Voltage":129,"Current":0.129}}
16:47:19.919 MQT: tele/EZPlug_6E6729/STATE = {"Time":"2024-04-24T16:47:19","Uptime":"52T14:01:19","UptimeSec":4543279,"Heap":30,"SleepMode":"Dynamic","Sleep":50,"LoadAvg":19,"MqttCount":105,"POWER1":"ON","Wifi":{"AP":1,"SSId":"SOME-WIFI","BSSId":"DE:AD:BE:EF:FA:DD","Channel":1,"Mode":"11n","RSSI":78,"Signal":-61,"LinkCount":88,"Downtime":"0T00:08:08"}}
```

Do note: these plugs report ON/OFF state changes immediately, but regular power use is reported every 5 minutes. For our purposes, this reporting latency is sufficient. This may not be the case for all applications, especially safety, medical or critical applications! BE CAREFUL!

From Grafana, with a simple dashboard (an excercise left to the reader!), we can see combined power consumption of both bicycle chargers and power consumption decreasing over time. In this specific case, we have turned on the smart plug with both bicycles fully charged.

![Charger power consumption when batteries are fully charged](bike-chargers-full.png)

[Charger power consumption when batteries are fully charged](bike-chargers-full.png)

An apparent pattern with both chargers seems to be that when the green light turns on (showing batteries as fully charged), combined power consumption is 10 watts or lower.

## tasmotaminder rule: turn chargers during off-peak hours and shut off after green lights are on

```yaml
# bike plug
- deviceId: EZPlug_6E6729
  # turn plug off immediately when consuming less 
  # than 8 watts - when the green lights are on
  powerTimer:
    power: 8
    powerComparison: lessThan
    action: off
  powerSchedules:
  # turn plug on at 10 PM
  - cron: 0 22 * * *
    action: on
```

With this rule in place, the chargers now turn on at 10 pm and turn off after charge is complete.

![Charger power consumption when batteries are fully charged](bike-chargers-running.png)

[Charger power consumption when batteries are fully charged](bike-chargers-running.png)

The above example shows data from a charging session where one bike was fully charged and the other needed charging.

## Impact of schedule on rule

We leave the bikes plugged in most of the time. We will move bikes and unplug chargers when doing stuff in the garage.

* If we leave the bikes plugged in
  * Smart plug turns on at 10 pm
  * Chargers run for a short period of time, with power consumption decreasing over time
  * Power consumption goes below our threshold, smart plug is turned off
* If the bikes are not plugged in
  * Smart plug turns on at 10 pm
  * Power consumption under our threshold, smart plug is turned off

[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://buymeacoffee.com/fernandosanchezjr)
