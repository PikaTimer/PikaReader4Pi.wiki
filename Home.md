# PikaReader4Pi

## Introduction
The PikaReder4Pi system is a set of python scripts that bridge the [PikaReader](https://github.com/PikaTimer/PikaReader) application with a standard Raspberry Pi system. It allows the the user to use physical buttons attached to the GPIO ports on the Pi to start and stop the reader, as well as providing support for LEDs and an LCD to show the status of the system. 

The reference implementation described below will allow you to build a standalone reader with a self-contained battery based power system, an isolated RFID Reader, and a GPS based time sync. All chip reads are stored on the SD card and the system, when combined with the [PikaDownloader](https://github.com/PikaTimer/PikaDownloader) utility, permits the user to either live stream the reads to their local timing system or record the reads in an offline reader for later retrieval. 


## Table of Contents:
* [Reference Parts List](Reference-Parts-List)
* [Prepping the Raspberry PI](Prepping-the-Raspberry-PI)
* Wiring Diagram
* Install / Configure PikaReader
* Install / Configure PikaReader4Pi 
* [Using the reader](Using-the-Reader)
* [Completed Unit Photos](PikaReader4Pi-Completed-Unit-Photos)