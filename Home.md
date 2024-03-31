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
- _Particle Boron (LTE)_

2. **Sensors options**: 
- _Hydros-21_
- _OTT-PLS 500_
- _MaxBotix Ultrasonic_

3. **RemoteLogger version**: 
- _Non-TPL Version_
- _TPL Chip Version_

### Data Logger Parts 

|Item|Non-TPL Version|TPL Version|Approx $ CAD|Link|
|-----|-----|-----|-----|-----|
|Feather M0|Yes|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|Featherwing|Yes|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|Latching Relay|Yes|No|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|RTC PCF8523|Yes|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|CR1220|Yes|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|Micro SD |Yes|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|3.7V LiPo 10,000 mAh|Yes|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|LiPo Fire Bag|Yes|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|10K Thermistor|Yes|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|JST-JST Jumper|Yes|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|Charge Controller|Yes|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|Solar Panel|Yes|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|Solar Panel Cable|Yes|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|Solar Panel Adapter|Yes|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|Micro-USB 5-pin|No|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|TPL 5110|No|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|RockBlock 9603|Yes|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|Antennae|Yes|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|- Option 1 10 pin picoblade|Yes|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|- Option 2 PN2222|
|Terminal Block 3P|
|Metal Plate|
|Case|
|Cable Gland 3-6.5mm M12|
|Cable Gland 5-10mm m18|

|Item|Non-TPL Version|TPL Version|Approx $ CAD|
|-----|-----|-----|-----|
|24 AWG Hookup Wire | 
|Desicants | 
|Shrink Wrap | 
|Nylon mounting screws | 
|Wood to mount boards to | 
|Cable extension with shield (5 x 24AWG) 1M|

## Sensors

1.  **Hydrometric** (In-stream)

    1.  [Hydros-21](https://www.metergroup.com/en/meter-environment/products/hydros-21-water-level-sensor-conductivity-temperature-depth) (\~900\$CAD) Water level, water temperature, electrical conductivity

    2.  [DFRobot](https://www.dfrobot.com/product-1863.html) (\~50\$CAD) Water level

    3.  [Analite 195](https://www.esonetyellowpages.com/manuals/manual-nep180_series_1254507878.pdf) (\~2500\$CAD) Turbidity

    4.  [DS18B20](https://www.adafruit.com/product/381) (\~10\$CAD) Water temperature

2.  **Hydrometric** (Non-contact)

    1.  [XL-MaxSonar® - WR/WRC MB7052 7m](https://www.digikey.ca/en/products/detail/maxbotix-inc/MB7052-100/7896790) (\~170\$CAD) Water level
    2.  [HRXL-MaxSonar-WR MB7368 10m](https://www.digikey.ca/en/products/detail/maxbotix-inc/MB7368-100/10279126) (\~206.08\$CAD) Water level

3.  **Climate** (Temp/RH/Snow)

    1.  [SHT-30](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/4099/10230011) (\~40\$CAD) Temp/RH

    2.  [MaxBotix 7052](https://www.digikey.ca/en/products/detail/maxbotix-inc/MB7052-100/7896790) (\~170\$CAD) Snow depth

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