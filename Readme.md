# Smart Relay Switch using NodeMCU (ESP8266) and Blynk

## Overview

This project connects a NodeMCU (ESP8266) to your home Wi-Fi so you can switch a mains-powered device, such as a 240 V bulb, on or off from a smartphone or tablet using the Blynk app, from anywhere with an internet connection.

Blynk is a platform with iOS and Android apps for controlling Arduino, Raspberry Pi and other internet-connected hardware. You build control panels by dragging and dropping widgets.

## The Problem

People waste a lot of electricity out of habit. Lights and appliances are left on for long periods, and phones are often left charging overnight. This wastes energy and money and can be dangerous. Overcharging a phone can shorten battery life and, in rare cases, cause overheating.

Humans consume a large share of Earth's resources without thought for the next generation. Overconsumption needs to stop, and this project is a small step towards reducing waste.

## The Solution

The device reduces electricity use and saves money by giving users remote control of their appliances. Almost everyone already carries a smartphone, so the device uses it as the control panel. You can switch the bulb on or off from anywhere.

## Features

- **Remote on/off control** from anywhere over the internet.
- **Home-screen buttons:** two widget buttons on the phone's home screen switch the load without opening the app.
- **Timer:** set on/off times in the Blynk app to avoid wasting power. Useful for overnight phone charging, room lighting, water heaters, space heating and other loads.

## Blynk Interface

Nowadays people can't do without a smartphone, so the phone is used as the controller. Once the NodeMCU is connected to your home Wi-Fi, the Blynk app controls the light through button widgets.

![Blynk app screenshots](https://user-images.githubusercontent.com/73076876/134830460-b7dd6946-b316-4940-a7d3-b9130543c2d3.png)

The home screen of the phone includes two widget buttons:

![Phone home screen with widget buttons](https://user-images.githubusercontent.com/73076876/134830548-7fbd013c-dfc3-4a12-87dc-483032f2777e.png)

### Overnight Charging Timer

Charging a phone overnight is not recommended, because overcharging can damage the battery. The Blynk app can set a timer to power the charger on for a set period and then turn it off automatically. The same timer can control housing heating, water boilers, lighting and other power sources.

## Circuit Design

The circuit was first sketched on paper and then built with physical components.

![Circuit diagram](https://user-images.githubusercontent.com/73076876/134830680-6aff35bb-f4b1-4f43-869d-3c44234ac87c.png)

## Components

1. ESP8266 module (NodeMCU)
2. Relay module (1)
3. Bulb
4. Heater or other appliance
5. Voltage regulator module
6. Mains AC power supply
7. Adapter: 240 V AC to 8 V DC
8. Toggle switches
9. Extension lead
10. Smartphone or tablet with the Blynk app

## Safety

Mains voltage can kill. All mains wiring must be fully insulated and enclosed before power is applied, and it should be done or checked by a qualified person. Confirm that the relay's rating covers the load before connecting it.
