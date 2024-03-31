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

|Item|Non-TPL|TPL|$CAD|Link|Comment|
|-----|-----|-----|-----|-----|-----|
|Feather M0|Yes|Yes|29$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|Micro controller unit|
|Featherwing|Yes|Yes|22$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2926/5959339)|Screw terminals for Feather M0|
|Latching Relay|Yes|**_No_**|12$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2923/5979892)|
|RTC PCF8523|Yes|Yes|10$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/3295/6238007)|
|CR1220 3V|Yes|Yes|1$|[Amazon](https://www.amazon.ca/CR1220-ECR1220-Lithium-Cell-Batteries/dp/B07542B14R/ref=sr_1_1_sspa?crid=2LFB4XHHCVEET&keywords=cr1220&qid=1690869545&s=electronics&sprefix=cr1220%2Celectronics%2C139&sr=1-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1)|
|Micro SD|Yes|Yes|5$|[Amazon](https://www.amazon.ca/Gigastone-32GB-U1-C10-Nintendo/dp/B07N73LB4T/ref=sr_1_1_sspa?crid=OR5WU7OB0YQC&dib=eyJ2IjoiMSJ9.YE8rUl2PAHY_hbGbYGvCiHy1-rr7TCjoVJmwH2jJoBq9L8hV1dNhDt82vhtc-FxmrXj3Fs3MlSvhxQ7JgMhEiCPICwdlnEo4-A2tsT7Tn76TORqLpU-g1NNRagnjp278_wtDeCm-NqrmOJI3rqSrw-s6zMvT0Q_2ksPST7OrrKKm6nibp8GcxWOHhSJAnnBwSqBL6dpS0Hwa3qXH1WNGypwxMOYXJAoRgH-EFTp6rrdP2H8BL8XAj5x8oKPD-3BUBlr9WnAK3VGXutV2UNB272_wnlOgo91pvw-lMuV8gNE.B99uprbpZtHUA-Jr69d55HBHI2rhod6GwS-8VlnZERQ&dib_tag=se&keywords=Micro%2BSD&qid=1711866902&s=electronics&sprefix=micro%2Bsd%2B%2Celectronics%2C147&sr=1-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&th=1)|
|3.7V LiPo 10,000 mAh|Yes|Yes|30$|[Adafruit](https://www.adafruit.com/product/5035)|
|LiPo Fire Bag|Yes|Yes|15$|[Amazon](https://www.amazon.ca/gp/product/B08KW2TL5G/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)|
|10K Thermistor|Yes|Yes|4$|[Adafruit](https://www.adafruit.com/product/372)|
|JST-JST Jumper|Yes|Yes|2$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/4714/13175532)|
|Charge Controller|Yes|Yes|15$|[Adafruit](https://www.adafruit.com/product/4755)|For lithium battery|
|Solar Panel|Yes|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|There are a lot of options for panels|
|Solar Panel Cable|Yes|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|Solar Panel Adapter|Yes|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|
|TPL 5110|**_No_**|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|Timer that controls power for entire unit|
|Micro-USB 5-pin|**_No_**|Yes|30$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|Required because TPL will be fried if connected to 3V pin and computer is plugged into the MCU|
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