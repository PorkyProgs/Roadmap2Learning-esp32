---
modified: 2026-07-18T15:52:07.641Z
title: null
---
# Roadmap training plan #

## Week 1 — Python foundations + RTOS orientation ##
- MicroPython
  - Install Thonny
  - Flash MicroPython firmware
  - Blink LED
  - Read a button
- FreeRTOS / ESP-IDF
  - Build & flash the “Hello World” example
  - Understand the ESP-IDF project structure
  - Read the first two chapters of the Packt book

Checkboxes:  
[ ] MicroPython installed
[x] LED blink
[ ] Button read
[x] ESP-IDF Hello World
[ ] Book chapters 1–2

## Week 2 — Networking basics ##
- MicroPython
  - Connect ESP32 to WiFi
  - Print IP address
  - Make a simple HTTP GET request
- FreeRTOS / ESP-IDF
  - Build the WiFi station example
  - Understand event loops
  - Read Packt book chapter on WiFi

Checkboxes:  
[ ] WiFi connect (MicroPython)
[ ] HTTP GET
[ ] ESP-IDF WiFi example
[ ] Event loop understood

## Week 3 — Sensors ##
- MicroPython
  - Read a DHT22 or BME280 sensor
  - Print values to serial
- FreeRTOS / ESP-IDF
  - Build a FreeRTOS task that reads a sensor
  - Add a queue to send data between tasks

Checkboxes:  
[ ] Sensor read (MicroPython)
[ ] FreeRTOS task created
[ ] Queue implemented

## Week 4 — MQTT ##
- MicroPython
  - Publish sensor data to MQTT
  - Subscribe and print messages
- FreeRTOS / ESP-IDF
  - Build MQTT example
  - Understand callbacks and reconnection logic

Checkboxes:  
[ ] MQTT publish
[ ] MQTT subscribe
[ ] ESP-IDF MQTT example

## Week 5 — Web server + multitasking ##
- MicroPython
  - Build a simple web server
  - Serve sensor data as JSON
- FreeRTOS / ESP-IDF
  - Create two FreeRTOS tasks
  - Use a queue or semaphore to coordinate

Checkboxes:  
[ ] MicroPython web server
[ ] Two FreeRTOS tasks
[ ] Synchronization primitive used

## Week 6 — ESP32-CAM ##
You already flashed code — excellent.
- MicroPython
  - Capture image
  - Stream MJPEG (optional)
- FreeRTOS / ESP-IDF
  - Build the ESP32-CAM example
  - Add a FreeRTOS task to process frames

Checkboxes:  
[ ] MicroPython camera capture
[ ] ESP-IDF camera example
[ ] Frame processing task

## Week 7 — Power management ##
- MicroPython
  - Deep sleep
  - Wake on timer

- FreeRTOS / ESP-IDF
  - Implement deep sleep in ESP-IDF
  - Measure wake-up time

Checkboxes:  
[ ] MicroPython deep sleep
[ ] ESP-IDF deep sleep
[ ] Wake-up measured

## Week 8 — Portfolio project ##
Choose one:
- Environmental sensor node
- Smart relay with web UI
- ESP32-CAM security node
- Energy monitor

Build it in both MicroPython and ESP-IDF.

Checkboxes:  
[ ] Project chosen
[ ] MicroPython version
[ ] ESP-IDF version
[ ] GitHub repo created

