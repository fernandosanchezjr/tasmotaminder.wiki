# EZPlug+ and Mr. Coffee: as little automation as needed

![My wife asked me not to post photos of the kitchen](mrcoffee.png) 

[Mr. Coffee coffee maker from Target](https://www.target.com/p/mr-coffee-12-cup-programmable-coffee-maker-black-stainless-steel/-/A-79767634)

## Our usage patterns

* We never brew on a set timer
  * Next time we should get the version without a timer!
* We often brew once a day, but some days may brew more than once
* We forget to turn this appliance off

## What we want

We want to hit the "BREW NOW" button and have the coffee maker run as expected. We want the coffee maker to not use a lot of power after a while.

## What we don't want

We don't want to have to add any additional steps to our workflow. We don't want to remember additional steps.

## Adding an EZPlug+

I have multiple [EZPlug+](https://www.th3dstudio.com/product/ezplug-open-source-wifi-smart-plug/) smartplugs. They are simple, work well and support MQTT. Here's a connection diagram:

![Connection diagram](coffee-plug-diagram-3x.png)

[Connection diagram](coffee-plug-diagram-3x.png)

On a Raspberry Pi 4B, I have the following components running:

* [mosquitto](https://mosquitto.org/): a simple and lightweight MQTT broker
* [mqtt2prometheus](https://github.com/hikhvar/mqtt2prometheus): exporter that translates MQTT topics to Prometheus metrics. Prometheus scrapes this service for metrics.
* [prometheus](https://prometheus.io/docs/introduction/overview/): monitoring and alerting toolkit for time series data. Grafana displays data from this service.
* [grafana](https://grafana.com/): visualization tool for time series data from Prometheus. We use it for pretty graphs.
* [tasmotaminder](https://github.com/fernandosanchezjr/tasmotaminder): manager for Tasmota smart plugs connected to an MQTT broker, made by the author of this wiki. :D

I have several smart plugs, but for the sake of this example we will focus on `coffee-plug`, which is already on the same network as the Raspberry Pi, and is connected to the MQTT broker. From the EZPlug+ console we can see messages like:

```
19:29:26.640 MQT: tele/EZPlug_10BFE3/SENSOR = {"Time":"2024-04-22T19:29:26","ENERGY":{"TotalStartTime":"2023-09-06T05:40:07","Total":49.125,"Yesterday":0.224,"Today":0.016,"Period": 0,"Power": 1,"ApparentPower": 8,"ReactivePower": 8,"Factor":0.10,"Voltage":132,"Current":0.062}}
19:34:26.668 MQT: tele/EZPlug_10BFE3/STATE = {"Time":"2024-04-22T19:34:26","Uptime":"21T22:20:56","UptimeSec":1894856,"Heap":32,"SleepMode":"Dynamic","Sleep":50,"LoadAvg":19,"MqttCount":39,"POWER1":"ON","Wifi":{"AP":1,"SSId":"SOME-WIFI","BSSId":"DE:AD:BE:EF:FA:DD","Channel":6,"Mode":"11n","RSSI":80,"Signal":-60,"LinkCount":23,"Downtime":"0T00:09:12"}}
19:34:26.676 MQT: tele/EZPlug_10BFE3/SENSOR = {"Time":"2024-04-22T19:34:26","ENERGY":{"TotalStartTime":"2023-09-06T05:40:07","Total":49.125,"Yesterday":0.224,"Today":0.016,"Period": 0,"Power": 1,"ApparentPower": 8,"ReactivePower": 8,"Factor":0.10,"Voltage":132,"Current":0.061}}
19:39:26.626 MQT: tele/EZPlug_10BFE3/STATE = {"Time":"2024-04-22T19:39:26","Uptime":"21T22:25:56","UptimeSec":1895156,"Heap":32,"SleepMode":"Dynamic","Sleep":50,"LoadAvg":19,"MqttCount":39,"POWER1":"ON","Wifi":{"AP":1,"SSId":"SOME-WIFI","BSSId":"DE:AD:BE:EF:FA:DD","Channel":6,"Mode":"11n","RSSI":84,"Signal":-58,"LinkCount":23,"Downtime":"0T00:09:12"}}
```

Do note: these plugs report ON/OFF state changes immediately, but regular power use is reported every 5 minutes. For our purposes, this reporting latency is sufficient. This may not be the case for all applications, especially safety, medical or critical applications! BE CAREFUL!

From Grafana, with a simple dashboard (an excercise left to the reader!), we can see power consumption of an idle Mr Coffee displaying a running clock:

![Mr Coffee power consumption at idle](mr-coffee-idle-grafana.png)

[Mr Coffee power consumption at idle](mr-coffee-idle-grafana.png)

In the graph we can see the plug reporting in at 1 Watt on idle.

## Mr. Coffee at runtime

![Mr Coffee power consumption at runtime](mr-coffee-running-grafana.png)

[Mr Coffee power consumption at runtime](mr-coffee-running-grafana.png)

At runtime, Mr. Coffee seems to draw a maximum 1050 Watts in pulses of about 10 minutes in duration, according to the EZPlug+. Due to metrics being reported every 5 minutes, we do not get better resolution, but for our application this is enough.

## tasmotaminder rule: attempt 1

I decided to try the following rule as a first attempt:

```yaml
- deviceId: EZPlug_10BFE3
  powerTimer:
    # device consumes more than 1 Watt
    power: 1
    # let the device run for 1 hour to brew and keep the coffee warm
    runtimeSeconds: 3600
    # reset after runtime - we want the device to return to a state where we can hit the `BREW NOW` button again
    # next time
    action: reset
```

This rule failed to have any effect on Mr. Coffee. While the reset was being received by the EZPlug+ and was visible in console logs, it was not having any effect on the appliance, which would continue its heating cycle.

I don't understand the inner workings of Mr. Coffee, but after some manual prodding of the EZPlug+ I found that adding a delay in the reset (OFF, then ON again) of at least 30 seconds seemed to "reset" Mr. Coffee and get it to forget its brewing cycle.

## tasmotaminder rule: attempt 2

```yaml
- deviceId: EZPlug_10BFE3
  # the coffeemaker will forget about the coffee cycle if powered off for a few seconds
  resetDurationSeconds: 300
  powerTimer:
    # device consumes more than 1 Watt
    power: 1
    # let the device run for 1 hour to brew and keep the coffee warm
    runtimeSeconds: 3600
    # reset after runtime - we want the device to return to a state where we can hit the `BREW NOW` button again
    # next time
    action: reset
```

For the second attempt, I added `resetDurationSeconds: 300` to set the interval between OFF and ON to 5 minutes. Mr. Coffee now stops heating up after an hour and we can hit the "BREW NOW" button any time we want.

[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://buymeacoffee.com/fernandosanchezjr)
