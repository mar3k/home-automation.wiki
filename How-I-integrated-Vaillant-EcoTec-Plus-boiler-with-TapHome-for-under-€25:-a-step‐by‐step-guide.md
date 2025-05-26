# Problem statement
I have a modern Vaillant gas heater (a combo for underfloor heating and domestic hot water) as well as have my home equipped with smart home system - in my case [TapHome](https://taphome.com/). I configured many useful automations (lightning, power management, blinds, ...) but realized that such an important component like heating and hot water management is not part of it. 

So I started searching. Vaillant offers you to buy [myVaillant Connect](https://www.vaillant.co.uk/product-systems/smart-controls/myvaillant-connect-internet-gateway/) internet gateway for ~ €150 and use a free Vaillant mobile app to control your system. But this would not solve my problem - there is no way to connect it with any home automation. I thought to myself there has to be a way!

# Introduction
After some research I found something I decided to try out. Part of me being an IT geek I guess. Mind you, some computer knowledge or a friend is necessary to avoid frustration.  

## My setup
- Vaillant ecoTEC gas heater with domestic hot water tank with equithermic regulation (external temperature sensor installed)
- Vaillant sensoComfort 720 heating control 
- TapHome

# Solution overview
There's two parts to the solution:

**HARDWARE**
* EBUS adapter

**SOFTWARE**
* ebusd 
* MQTT broker/server

## EBUS Adapter
!This should be performed by a qualified person to avoid health or financial damage if not careful. If you are not sure what you're doing, stay away!

The only hardware you need is an EBUS adapter. It's a tiny PCB which costs around €20 and must be wired to Vaillant's EBUS bus (in my case it was connector on the heater's circuit board). I purchased this one https://www.elecrow.com/ebus-to-wifi-adapter-module-v5-2.html but there's few other options.

To avoid frustration I advise you to power this specific adapter from a USB-C port instead of relying on ebus power supply itself. Check out adapter's documentation for your specific SW version. I was experiencing various issues like outdoor temperature sensor reporting -40°C and many signals unavailable (read timeout).

1. plug the adapter into Vaillant's EBUS connector and USB-C-powered plug so it'll come online (in my case I opened heater's front and based on the manual accessed the circuit board, see BUS +/- connectors): 

![image](https://github.com/user-attachments/assets/43e711be-5378-4be0-802a-9058690a66ec)

2. on your mobile or a PC search for adapter's WIFI AP and connect to it.
3. go to http://esp-ebus.local/config and configure your WIFI settings. I didn't have to change PWM number.

![image](https://github.com/user-attachments/assets/d6415a58-b553-41c9-95c7-f56c06e38984)

4. after applying the changes, switch back to your WIFI and go to http://esp-ebus.local/status. This should display status information like this:

![image](https://github.com/user-attachments/assets/6f21ae13-022a-40bd-816c-09d550eec494)

This part of setup is now completed.

## EBUSD daemon software
Now that we have EBUS signals captured and transmitted via WIFI to TCP port on the network, we need to capture those. For this we need to run ebusd - a software generously developed and maintained here https://github.com/john30/ebusd. 

Where to run it is up to you. Ideally on a machine running 24/7 which doesn't consume tons of electricity. My choice was easy as I was just starting to set up my home automation ecosystem. I opted for Raspberry PI 5 mini computer (I think you can run it directly on HA hardware as well).

Although you can run it as a Docker and this was my choice from the beginning (quick and seamless), eventually I had to install and run it normally. Why? Because this software needs to work with ebusd configuration utility (https://github.com/john30/ebusd-configuration) and I stumble across numerous problems using it out of the box. To spare you hassle and time, here's what I did:

1. Install this ARM64 package https://github.com/john30/ebusd/releases/download/25.1/ebusd-25.1_arm64-bookworm_mqtt1.deb with MQTT support.
1. Edit /etc/default/ebusd to add your configuration. Mine was tweaked many times and settled on the following:

```
EBUSD_OPTS="--scanconfig --configpath=/home/mar3k/projects/ebusd-configuration/ebusd-2.1.x/en/ --enablehex --accesslevel=* -d ens:<ebus-adapter-ip>:3335 --mqtthost=<mqtt-broker-ip> --mqttport=1883 --mqttuser=<mqttusername> --mqttpass=<mqttpassword> --mqttinsecure --mqttjson --latency=200000"
```

Where:
- ebus-adapter-ip: is the IP of ebus adapter on the network (could also work with mDNS like esp-ebus.local but I wasn't successful)
- mqtt-broker-ip: is the IP of your MQTT server/broker - in my case TapHome Core IP (again should work with mDNS but I wasn't successful)
- --configpath: is the path to ebusd configuration directory on my Raspberry PI. More on this below.

1. Set it to start it automatically on startup:
```
sudo systemctl enable ebusd
sudo chkconfig ebusd on
```
1. On startup, ebusd will scan your ebus and will attempt to retrieve the configuration automatically. In my case running the below command showed me the below information:
```
mar3k@raspberrypi:~ $ ebusctl info
version: ebusd 24.1.24.1
device: 192.168.0.121:3335, TCP, enhanced
access: *
signal: acquired
...
address 03: master #11
address 08: slave #11, scanned "MF=Vaillant;ID=BAI00;SW=1104;HW=7603", loaded "vaillant/bai.308523.inc", "vaillant/08.bai.csv"
address 10: master #2
address 15: slave #2, scanned "MF=Vaillant;ID=CTLV3;SW=0709;HW=3704", loaded "vaillant/15.ctlv3.csv"
address 31: master #8, ebusd
address 36: slave #8, ebusd
```
This means I have 3 ebus devices correctly detected in my configuration: gas heater, SensoComfort 720/3 controller and ebusd adapter.
1. Start tailing ebusd logs to make sure software works as expected:
```
tail -f /var/log/ebusd.log
```

## MQTT Broker/Server
The whole integration relies on MQTT protocol which exchanges data between MQTT-supported devices. You will need an MQTT broker/server. In my case TapHome provides it out of the box (HA does it too afaik). But to see what's going on inside MQTT, I need MQTT Explorer program installed. 

1. Download and install MQTT Explorer. On Raspberry OS it can be done like this:
```
dpkg -i Downloads/MQTT-Explorer_0.4.0-beta.6_armv7l.deb
```
1. Open it up and connect to your MQTT broker/server:

![image](https://github.com/user-attachments/assets/88efd336-2a80-417d-a332-f57fd897648f)

## Solution summary
So now we have an ebus adapter connected to Vaillant device, transmitting ebus signals over WIFI to TCP port on the network. We have ebusd daemon running on the network computer observing TCP port and sending ebus data to MQTT broker/server. MQTT Explorer software should give us a good overview of what kind of information we can retrieve and use in our home automation system.

## Practical tips
### EBUSD configuration files
Using cloud-based configuration files didn't work for me as these configurations are not always accurate for latest Vaillant devices. In my case, SensoCOMFORT 720/3 wasn't fully supported and was reading template for 720/2 or older resulting in many missing signals or no signals at all.

By spending tons of time on ebusd/vaillant forums, trying out a lot of stuff (thanks to https://github.com/jonesPD/ebusd-configuration, https://github.com/burmistrzak/ebusd-configuration) I settled on the below configuration for my setup: 1 zone only:

https://github.com/mar3k/ebusd-configuration/tree/master/ebusd-2.1.x/en

### EBUSD data
Relying on EBUS exchange of data between devices won't work in your home automation. You will have to regularly query ebus for latest data. Only signals which are required to be exchanged between Vaillant devices are sent over ebus. Signals which are only needed for a single device (like SensoCOMFORT regulator) are not sent to ebus out-of-the-box. You have to query them either using ebusd CLI or using MQTT /get or /set topic structure.

Example of querying current room temperature via ebusd:
```
ebusctl r -f -c ctlv3 z1RoomTemp
```
Same but done via MQTT on TapHome:
```
MQTTPUBLISH("/ebusd/ctlv3/z1RoomTemp/get");
```

### TapHome Vaillant dashboard
Over time I created a Vaillant dashboard showing the most important information with ability to control some of the parameters of the heating system (desired room temperature, desired hot water temperature, hot water boost, quick ventilation, ...). Here's how it looks:

![image](https://github.com/user-attachments/assets/83ad52bb-2012-46cf-b6d5-df9b279d1d53)

TapHome template (draft version) is available at https://github.com/mar3k/packetparser_templates/blob/official/Zigbee2MQTT/VaillantEcoTecPlus-SensoComfort720.xml

# Verdict
I successfully solved the problem I originally set out to conquer with some hassle but a huge learning opportunity. As a result I am now able to monitor and manage my heating system from within my home automation software. I can still configure most of Vaillant's parameters using SensoComfort 720 heating control but the most important parameters can also be managed by TapHome - win-win situation! If you're facing the same problem, don't hesitate and try it out. Good luck!
