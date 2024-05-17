Welcome to the RemoteLogger wiki!

# Project Overview 

RemoteLogger was borne out of a need for a low cost data logger with satellite telemetry capabilities for environmental monitoring in Northern British Columbia. We have had many prototypes, each with pros and cons. Our team consists of hydrologists and geographers, not electrical engineers or software developpers. The project is a working prototype and seeks to become scallable with custom chip printing and simplified designs in the future.

# Build a RemoteLogger

To build a RemoteLogger, you will need to source multiple off-the-shelf components from websites like Digikey or Mouser, then solder and assemble the loggers following our wiring diagrams, and decide on where the data will be sent and how it will be presented. There are currently a few different version of the data logger, each with their pros and cons and individual parts lists. 

## Versions

We have many versions of the data logger. They mix and match the following three options: 

1. **RemoteLogger version**: 
  - _Non-TPL Version_
    - Versatile timing controlled by code
    - Able to sample exactly on specific intervals, e.g. 10:10:00 AM, 10:20:00 AM, 10:30:00 AM
    - Uses deep sleep and watchdog timers to manage intervals and resets
    - Prone to hang ups! 
  - _TPL Chip Version_
    - Less versatile timing (controlled mechanically using switches) 
    - Extremely low power consumption between samples! 
    - Resets logger from scratch at every sample (avoids hang ups) 
    - Turns back on if battery dies and charges back up.
2. **Telemetry options**: 
  - _No telemetry_
  - _RockBlock 9603 (Iridium)_
  - _Particle Boron (LTE)_ (coming soon)
3. **Sensors options**: 
  - _Hydrometric_ (In-stream)
    - [Hydros-21](https://www.metergroup.com/en/meter-environment/products/hydros-21-water-level-sensor-conductivity-temperature-depth) (\~900\$CAD) Water level, water temperature, electrical conductivity
    - [OTT-PLS 500](https://www.ott.com/products/water-level-1/ott-pls-500-pressure-level-sensor-2494/) (\~2900\$CAD) Water level, water temperature
    - [DFRobot](https://www.dfrobot.com/product-1863.html) (\~50\$CAD) Water level
    - [Analite 195](https://www.esonetyellowpages.com/manuals/manual-nep180_series_1254507878.pdf) (\~2500\$CAD) Turbidity
    - [DS18B20](https://www.adafruit.com/product/381) (\~10\$CAD) Water temperature
  - _Hydrometric_ (Non-contact)
    - [XL-MaxSonar® - WR/WRC MB7052 7m](https://www.digikey.ca/en/products/detail/maxbotix-inc/MB7052-100/7896790) (\~170\$CAD) Water level
    - [HRXL-MaxSonar-WR MB7368 10m](https://www.digikey.ca/en/products/detail/maxbotix-inc/MB7368-100/10279126) (\~206.08\$CAD) Water level
  - _Climate_ (Temp/RH/Snow)
    - [SHT-30](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/4099/10230011) (\~40\$CAD) Temp/RH
    - [MaxBotix 7052](https://www.digikey.ca/en/products/detail/maxbotix-inc/MB7052-100/7896790) (\~170\$CAD) Snow depth

## Parts List

|Item|Non-TPL|TPL|$CAD|Link|Comment|
|-----|-----|-----|-----|-----|-----|
|Feather M0|Yes|Yes|29$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2796/5804105)|Micro controller unit|
|Featherwing|Yes|Yes|22$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2926/5959339)|Screw terminals for Feather M0|
|Latching Relay|Yes|**_No_**|12$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/2923/5979892)|Useful for disconnecting sensors from power source|
|RTC PCF8523|Yes|Yes|10$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/3295/6238007)|Clock|
|CR1220 3V|Yes|Yes|1$|[Amazon](https://www.amazon.ca/CR1220-ECR1220-Lithium-Cell-Batteries/dp/B07542B14R/ref=sr_1_1_sspa?crid=2LFB4XHHCVEET&keywords=cr1220&qid=1690869545&s=electronics&sprefix=cr1220%2Celectronics%2C139&sr=1-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1)|Clock battery|
|Micro SD|Yes|Yes|5$|[Amazon](https://www.amazon.ca/Gigastone-32GB-U1-C10-Nintendo/dp/B07N73LB4T/ref=sr_1_1_sspa?crid=OR5WU7OB0YQC&dib=eyJ2IjoiMSJ9.YE8rUl2PAHY_hbGbYGvCiHy1-rr7TCjoVJmwH2jJoBq9L8hV1dNhDt82vhtc-FxmrXj3Fs3MlSvhxQ7JgMhEiCPICwdlnEo4-A2tsT7Tn76TORqLpU-g1NNRagnjp278_wtDeCm-NqrmOJI3rqSrw-s6zMvT0Q_2ksPST7OrrKKm6nibp8GcxWOHhSJAnnBwSqBL6dpS0Hwa3qXH1WNGypwxMOYXJAoRgH-EFTp6rrdP2H8BL8XAj5x8oKPD-3BUBlr9WnAK3VGXutV2UNB272_wnlOgo91pvw-lMuV8gNE.B99uprbpZtHUA-Jr69d55HBHI2rhod6GwS-8VlnZERQ&dib_tag=se&keywords=Micro%2BSD&qid=1711866902&s=electronics&sprefix=micro%2Bsd%2B%2Celectronics%2C147&sr=1-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&th=1)|>8GB|
|3.7V LiPo 10,000 mAh|Yes|Yes|30$|[Adafruit](https://www.adafruit.com/product/5035)|High capacity battery with JST connection|
|LiPo Fire Bag (optional)|Yes|Yes|15$|[Amazon](https://www.amazon.ca/gp/product/B08KW2TL5G/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)|Fire proof bag for lipo|
|Charge Controller|Yes|Yes|15$|[Adafruit](https://www.adafruit.com/product/4755)|For lithium battery|
|10K Thermistor (optional)|Yes|Yes|4$|[Adafruit](https://www.adafruit.com/product/372)|Used by charge controller to limit charging in very hot or cold temps|
|JST-JST Jumper|Yes|Yes|2$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/4714/13175532)|Easy connection between charge controller and TPL 5110 or Feather M0|
|Solar Panel|Yes|Yes|120$|[Mouser](https://www.mouser.ca/ProductDetail/Adafruit/5369?qs=T%252BzbugeAwjg4nsLAmEGA1A%3D%3D)|There are a lot of options for panels|
|Solar Panel Cable|Yes|Yes|6$|[Digikey](https://www.digikey.ca/en/products/detail/tensility-international-corp/CA-2216/1129479)|
|Solar Panel Adapter|Yes|Yes|3$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/4287/10287032)|
|TPL 5110|**_No_**|Yes|11$|[Digikey](https://www.digikey.ca/en/products/detail/sparkfun-electronics/PRT-15353/10244128)|Timer that controls power for entire unit|
|Micro-USB 5-pin|**_No_**|Yes|10$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/3972/9826284?utm_adgroup=&utm_source=google&utm_medium=cpc&utm_campaign=Pmax_Shopping_DK%2B%20Supplier_GEM%20Suppliers&utm_term=&utm_content=&utm_id=go_cmp-21018510932_adg-_ad-__dev-c_ext-_prd-9826284_sig-Cj0KCQjwgJyyBhCGARIsAK8LVLNH-uUj1o-Yg0dp7t8juYnpWFs6AIbj_ZOeQ1uLjHOFsBE2aq4o9XMaAntAEALw_wcB&gad_source=1&gclid=Cj0KCQjwgJyyBhCGARIsAK8LVLNH-uUj1o-Yg0dp7t8juYnpWFs6AIbj_ZOeQ1uLjHOFsBE2aq4o9XMaAntAEALw_wcB)|Required because TPL will be fried if connected to 3V pin and computer is plugged into the MCU|
|RockBlock 9603|Yes|Yes|405$|[Adafruit](https://www.adafruit.com/product/4521)|
|RockBlock Antennae|Optional|Optional|127$|[Digikey](https://www.digikey.ca/en/products/detail/taoglas-limited/IAA-01-121111/2332661)|
|RockBlock Metal Plate|Optional|Optional|5$|[Hardware Store](https://www.homedepot.ca/product/paulin-6-x-18-inch-16-gauge-steel-sheet/1000861865?eid=PS_GOOGLE_D25H%20-%20E-Comm_GGL_Shopping_PLA_EN_Hardware_Hardware__PRODUCT_GROUP_pla-1640865175826&gclid=CjwKCAjwt52mBhB5EiwA05YKo3DtEeMO5ZfuEN30yGz32r5iy7peNJhYW1x35Y_PcesGT0Z2AFNZ9xoCLDgQAvD_BwE&gclsrc=aw.ds)|Optional to help boost signal from Antennae, need to cut to fit inside data logger|
|RockBlock - Option 1 10 pin picoblade|Yes|Yes|2$|[Adafruit](https://www.adafruit.com/product/4930)[Digikey](https://www.digikey.ca/en/products/detail/molex/0151341000/7928363?utm_adgroup=&utm_source=google&utm_medium=cpc&utm_campaign=PMax%20Shopping_Product_New%20Customer%20Acquisition&utm_term=&productid=7928363&utm_content=&utm_id=go_cmp-19909744982_adg-_ad-__dev-c_ext-_prd-7928363_sig-Cj0KCQjwk6SwBhDPARIsAJ59GweKLJW5lhhzg4ux4uJ_CZmlxxRHTKdTrsl5-Ldmuvf0sNaVkypmRZgaAqd8EALw_wcB&gad_source=1&gclid=Cj0KCQjwk6SwBhDPARIsAJ59GweKLJW5lhhzg4ux4uJ_CZmlxxRHTKdTrsl5-Ldmuvf0sNaVkypmRZgaAqd8EALw_wcB)|
|RockBlock - Option 2 PN2222|Yes|Yes|0.5$|[Adafruit](https://www.adafruit.com/product/756)|Transistor option for power control|
|RockBlock - Option 2 Terminal Block 3P|Yes|Yes|3$|[Digikey](https://www.digikey.ca/en/products/detail/te-connectivity-amp-connectors/282834-3/1153264)|To connect PN2222|
|Case|Yes|Yes|70$|[Digikey](https://www.digikey.ca/en/products/detail/bud-industries/PTQ-11058/13907380)|
|Cable Gland 3-6.5mm M12|Yes|Yes|3$|[Digikey](https://www.digikey.ca/en/products/detail/amphenol-industrial-operations/AIO-CSM12/3904956)|
|Cable Gland 5-10mm m18|Yes|Yes|3$|[Digikey](https://www.digikey.ca/en/products/detail/amphenol-industrial-operations/AIO-CSM18/3904948)|
|Bulk 24 AWG Hookup Wire|Yes|Yes|$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/3174/6198257)|
|Bulk Desicants|Yes|Yes|$|[Amazon](https://www.amazon.ca/Dry-Premium-Packets-Desiccants-Dehumidifier/dp/B00VJ02VMK/ref=sxts_rp_s_1_0?content-id=amzn1.sym.852cfc8b-1c03-4e66-a255-23c00e9b0072%3Aamzn1.sym.852cfc8b-1c03-4e66-a255-23c00e9b0072&cv_ct_cx=desiccants&hvadid=249751390777&hvdev=c&hvlocphy=9001480&hvnetw=g&hvqmt=e&hvrand=17567589881241820109&hvtargid=kwd-324000731735&hydadcr=20848_10090735&keywords=desiccants&pd_rd_i=B00VJ02VMK&pd_rd_r=39c2c56a-01bd-4f72-bb7d-82119c257a2a&pd_rd_w=Yz2w3&pd_rd_wg=4lUgM&pf_rd_p=852cfc8b-1c03-4e66-a255-23c00e9b0072&pf_rd_r=Z9N6WBCQEEKBS6K19JR7&qid=1690871226&sbo=RZvfv%2F%2FHxDF%2BO5021pAnSA%3D%3D&sr=1-1-f0029781-b79b-4b60-9cb0-eeda4dea34d6)|
|Bulk Shrink Wrap|Yes|Yes|$|[Amazon](https://www.amazon.ca/xrime-850pcs-Shrink-Tubing-Assortment/dp/B07MJLJKVC/ref=asc_df_B07MJLJKVC/?tag=googleshopc0c-20&linkCode=df0&hvadid=292944236606&hvpos=&hvnetw=g&hvrand=3385782868889843414&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9001480&hvtargid=pla-646785267770&psc=1)|
|Nylon mounting screws|Yes|Yes|$|[Digikey](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/3299/6596885)|
|Wood to mount boards to|Yes|Yes|$|[Home depot](https://www.homedepot.ca/product/alexandria-moulding-1-8-inch-x-48-inch-x-48-inch-hardboard-panel/1000132235?rrec=true)|
|Cable extension with shield (5 x 24AWG) 1M|Optional|Optional|$|[Digikey](https://www.digikey.ca/en/products/detail/tensility-international-corp/30-01043/9607986)|

## Wiring Diagrams

Static link [here](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=wiring_diagrams#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1zpojJeBlbEh9h4pzuZQIIECp_Tf073Q2%26export%3Ddownload).

## Assembly

  - Order equipment
  - Set-up work station
  - Solder components that require it
  - Assemble using wiring diagram
  - RockBlock 9603: Two LEDs to indicate power status. The Red LED indicates the presence of a DC power supply. The Green LED indicates that the super capacitor has sufficient charge to switch on the Iridium module, and successfully transmit. If the Green LED is flashing, this can indicate the modem is drawing too much current from the supply. Try connecting the unit to another supply ie a USB power supply instead of a computer. If it is still flashing, this can indicate a faulty modem or cable. [Wiring](https://docs.rockblock.rock7.com/docs/connectors). Ensure RockBlock is wired for the internal (Patch) or external (SMA) antennae [See here](https://docs.rockblock.rock7.com/docs/switching-rockblock-9603-antenna-mode)
  - [TPL 5110](https://learn.sparkfun.com/tutorials/tpl5110-nano-power-timer-hookup-guide) switches - Set timer at 15 min (D+E)
    <p align="center"><br><a href ="https://github.com/bevingtona/RemoteLogger/assets/9651129/33891c1f-7433-4546-b77f-0f164ce9344c", target = "_blank">
    <img src="https://github.com/bevingtona/RemoteLogger/assets/9651129/33891c1f-7433-4546-b77f-0f164ce9344c" width="300"></a><br></p>
  - Charge controller
    - Charge controller: Cut 'therm' trace if thermistor is connected, cut 1.0A trace and solder 1.5A trace for faster charging, test charge rate by connecting multimeter (10A to OUT, COM to GRD) and set multimeter to 200mA, should read 1.5A ([Data sheet](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-bq24074-universal-usb-dc-solar-charger-breakout.pdf))

# Code 

## Arduino 

1. Install Arduino IDE 
2. Add Adafruit board library: Since we use the Adafruit M0, follow https://learn.adafruit.com/adafruit-feather-m0-basic-proto/setup

## Libraries
## Pushing Code 
## RockBlock
- Error codes 
  - 0 = ISBD_SUCCESS
  - 1 = ISBD_ALREADY_AWAKE
  - 2 = ISBD_SERIAL_FAILURE
  - 3 = ISBD_PROTOCOL_ERROR
  - 4 = ISBD_CANCELLED
  - 5 = ISBD_NO_MODEM_DETECTED
  - 6 = ISBD_SBDIX_FATAL_ERROR
  - 7 = ISBD_SENDRECEIVE_TIMEOUT
  - 8 = ISBD_RX_OVERFLOW
  - 9 = ISBD_REENTRANT
  - 10 = ISBD_IS_ASLEEP
  - 11 = ISBD_NO_SLEEP_PIN

# Server and Database

## Apache2
## CGI Script
## Postgres
## R Shiny 

-   Estimate battery life

    -   Connect a multimeter in serial to the JST power cable in (need to cut it and add aligator clips on positive lead). Change multimeter to A. Change red terminal to A, and black to COM.

    -   On the hydros-21 setup, we measured: sleep as 30 milliamps, measurements as 90 milliamps, and iridium transmissions as 245 milliamps.

        ```{r}
        sleep <- 30
        msmt <- 90
        irid <- 245

        Load_current_avgH = 
          (
            (irid * (5/60) * 12) + # 5 min, 12 times per day
            (msmt * (1/60)/4 * 24 * 6) + # 25 seconds every 10 min
            (sleep * (58/60) * 24) # roughly 58 minutes per hour
          )/24 # Average hourly

        # Battery capacity in milliamphours
        mAmp_hour_rating = 10000 

        # Hours_running
        mAmp_hour_rating / Load_current_avgH #= 241 hours

        # Days_running
        mAmp_hour_rating / Load_current_avgH / 24 #= 10 days
        ```

# Extra ..

## Setup PostgreSQL in the cloud

## Setup CGI in the cloud

## Send data to PostgreSQL database via CGI

## Setup R Shiny App in the cloud

## Reminders: Database commands

Linux commands

1.  Change directory: cd
2.  Copy file: cp source.py dest.py
3.  Edit file: vim cgi.py
4.  Vim edit: i
5.  Vim save: Esc :w
6.  Vim save and close: Esc :x
7.  CGI location: cd ../../var/www

Post data to

1.  <http://IPADDRESS/CGI.py?data=HEX&imei=1>
