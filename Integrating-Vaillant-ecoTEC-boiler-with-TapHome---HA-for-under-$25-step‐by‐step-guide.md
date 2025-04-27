# Problem statement
You own a Vaillant gas boiler (or a heat pump) and are a fan of smarthome solutions like TapHome (or Home Assistant or similar). You would like to have your home automation system talking to Vaillant to read and control it. Vaillant offers you to buy myConnect internet gateway for $150 and use a free Vaillant mobile app to control your system. You hate to spend this money on something which won't solve your problem anyway. 

# Introduction
I am going to explain in a step-by-step guide how to read and write Vaillant data through TapHome (similar applies to Home Assistant or any other home automation system). Some IT/technical knowledge or a friend is necessary to avoid frustration. In my case I recently renovated my home, installed TapHome and Vaillant but didn't have time to think how to get both of them to talk together. Upon moving in and switching on all the devices, I began wondering how to solve it. Vaillant unfortunately doesn't use industry standard Modbus protocol but EBUS which makes it less friendly for integrations. 

## My setup
- Vaillant ecoTEC gas heater with domestic hot water tank + equithermic regulation (external temperature sensor installed)
- Vaillant sensoComfort 720 thermostat 
- TapHome home automation system

# Solution overview
The following is needed to solve the problem:

**HARDWARE**
* EBUS adapter (small hardware for $20)

**SOFTWARE**
* ebusd daemon 
* MQTT broker/server

## EBUS Adapter
! This should be performed by a qualified person to avoid health or financial damage if not careful !

The only hardware you need is an ebus adapter. It's a tiny PCB which costs around $20 and must be connected to Vaillant boiler's EBUS connector inside the boiler. I purchased this one https://www.elecrow.com/ebus-to-wifi-adapter-module-v5-2.html

To avoid frustration I advise you to power this specific adapter from a USB-C port instead of relying on ebus itself. Check out adapter's documentation for your specific SW version. I was experiencing various issues like outdoor temperature sensor reporting -40 C and many signals unavailable (read timeout).

1. plug the adapter into Vaillant's EBUS connector and USB-C-powered plug so it'll come online.
2. on your mobile or a PC search for adapter's WIFI AP and connect to it.
3. go to http://esp-ebus.local/config and configure your WIFI settings. I didn't have to change PWM number.

![image](https://github.com/user-attachments/assets/d6415a58-b553-41c9-95c7-f56c06e38984)

4. after applying the changes, switch back to your WIFI and go to http://esp-ebus.local/status. This should display status information like this:

![image](https://github.com/user-attachments/assets/6f21ae13-022a-40bd-816c-09d550eec494)

This part of setup is now completed.

## EBUSD daemon software
...