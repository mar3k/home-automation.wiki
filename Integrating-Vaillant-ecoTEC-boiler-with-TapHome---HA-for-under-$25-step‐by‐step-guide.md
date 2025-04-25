# Problem statement
You own a Vaillant gas boiler (or a heat pump) and are a fan of smarthome solutions like TapHome (or Home Assistant or similar). You would like to have your home automation system talking to Vaillant to read and control it. Vaillant offers you to buy myConnect internet gateway for $150 and use a free Vaillant mobile app to control your system. You hate to spend this money on something which won't solve your problem anyway. 

# Introduction
I am going to explain in a step-by-step guide how to read and write Vaillant data in TapHome (similar applies to Home Assistant or any other home automation system). Some IT/technical knowledge or a friend is necessary to avoid frustration. In my case I recently renovated my home, installed TapHome and Vaillant but didn't have time to think how to get both of them to talk together. Upon moving in and switching on all the devices, I began wondering how to solve it. Vaillant unfortunately doesn't use industry standard Modbus protocol but EBUS which makes it less friendly for integrations. 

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

To avoid frustration I advise you to power this adapter from a USB-C port instead of relying on ebus itself. Check out adapter's documentation for your specific SW version ...

