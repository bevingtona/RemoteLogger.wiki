Welcome to the RemoteLogger wiki!

## Project Overview 

RemoteLogger was borne out of a need for a low cost data logger with satellite telemetry capabilities for environmental monitoring in Northern British Columbia. We have had many prototypes, each with pros and cons. Our team consists of hydrologists and geographers, not electrical engineers or software developpers. The project is a working prototype and seeks to become scallable with custom chip printing and simplified designs in the future.

## Build 

To build a remote logger, you will need to source multiple off-the-shelf components from websites like Digikey or Mouser, then solder and assemble the loggers following our wiring diagrams, and decide on where the data will be sent and how it will be presented. There are currently a few different version of the data logger, each with their pros and cons and individual parts lists. 

### Versions

We have many versions of the data logger. They mix and match the following three options: 

1. **Telemetry options**: 
- _No telemetry_
- _RockBlock 9603 (Iridium)_
- _M138 (SWARM)_
- _Particle Boron (LTE)_

2. **Sensors options**: 
- _Hydros-21_
- _OTT-PLS 500_
- _MaxBotix Ultrasonic_

3. **RemoteLogger version**: 
- _Non-TPL Version_
- _TPL Chip Version_

### Parts 

### Wiring Diagrams

## Code 

### Arduino 
### Libraries
### Pushing Code 

## Telemetry

### RockBlock
### SWARM 
### Particle Boron 

## Server and Database

### Apache2
### CGI Script
### Postgres

## Web Display

### R Shiny 