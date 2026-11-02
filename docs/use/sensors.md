# Sensors
Subscribe to all the messages with mosquitto or open your MQTT client software:

`    sudo mosquitto_sub -t +/# -v`

### ADC
The raw reading (0-1023 on ESP8266, 0-4095 on ESP32) is transmitted via MQTT when it changes by more than `ThresholdReadingADC`, or every `MinTimeInSecBetweenPublishingADC` seconds if set (see config_ADC.h).
`home/OpenMQTTGateway/ADCtoMQTT {"adc":543}`

When `ADC_DIVIDER` is defined, the voltage before the divider is added in volts, shown in the WebUI, on the display and on the WebUI Information page, and discovered by Home Assistant as a voltage sensor named by `ADC_VOLT_NAME`. On ESP32 it uses the chip's factory ADC calibration.
`home/OpenMQTTGateway/ADCtoMQTT {"adc":2350,"adc_reads":8,"volt":3.92}`

#### LILYGO LoRa32 V2.1 battery voltage
The `lilygo-rtl_433`, `lilygo-rtl_433-fsk`, `lilygo-ble` and `ttgo-lora32-v21` environments report the LiPo battery voltage, read through the board's 100K/100K divider on GPIO35. It is measured every minute and published on change or at least every 5 minutes, as "ADC: Battery voltage" in Home Assistant.

* It is the battery voltage, not a charge percentage. A single-cell LiPo is roughly 4.2 V full and 3.3 V empty whatever its capacity, so the battery size does not need to be configured.
* While USB is connected the charger holds the reading near 4.1-4.2 V; it only falls once the board runs from the battery.
* Without a battery connected the reading follows the charger output and is not meaningful.
* GPIO35 is wired to the divider on the board. To use it for something else, remove the ADC flags from your environment or build with `-UZsensorADC`.

### DHT
You will receive every TimeBetweenReadingDHT (set into config_DHT.h) the DHT measurement (30s per default).

`home/OpenMQTTGateway/DHTtoMQTT {"tempc":21,"tempf":69.8,"hum":51}`

If you want to don't resend value when it is the same you can set dht_always = false in config_DHT.h

### HTU21
You will receive the HTU21 sensor readings every TimeBetweenReadinghtu21 (set into config_HTU21.h) (30s by default).

`home/OpenMQTTGateway/CLIMAtoMQTT/htu {"tempc":25.34064,"tempf":77.61314,"hum":56.53052}`

If you don't want to resend values that haven't changed you can set htu21_always = false in config_HTU21.h

### AHTx0 (AHT10 and AHT20)
You will receive the AHT sensor readings every TimeBetweenReadingAHTx0 (set into config_AHTx0.h) (30s by default).

`home/OpenMQTTGateway/CLIMAtoMQTT/aht { "tempc": 27.48108, "tempf": 81.46594, "hum": 48.90614 }`

If you don't want to resend values that haven't changed you can set AHTx0_always = false in config_AHTx0.h

### DS18x20
You will receive the DS18x20 sensor readings every DS1820_INTERVAL_SEC (set into config_DS1820.h) (60s by default).
Each sensor will be published under the following topic using each sensors' address.

`home/OpenMQTTGateway/CLIMAtoMQTT/ds1820/0x0000000000000000 {"tempc":27.8, "tempf":82.04, "type":"DS18B20","res":"12bit\n","addr":"0x28616411907650bc"}`

The units for temperature readings are sent in Celsius by default can be changed to Fahrenheit by setting DS1820_FAHRENHEIT = true in in config_DS1820.h

If you don't want to resend values that haven't changed you can set DS1820_ALWAYS = false in config_DS1820.h

### HCSR501
A boolean value of the PIR sensors state is sent when a state change occurs. The length of time that the PIR stays in a triggered state depends on the PIR hardware and is not changed by OpenMQTTGateway.

`home/OpenMQTTGateway/HCSR501toMQTT {"presence":"false"}`

You can have another PIN mirror the value of the PIR sensor output by adding the following to config_HCSR501.h
This can be useful if you would like to connect an LED to turn on when motion is detected.

`#define HCSR501_LED_NOTIFY_GPIO 4`

This notification pin can be inverted if driving directly or through a transistor/mosfet.
`#define INVERT_LED_NOTIFY true`

### RN8209
You will receive every `TimeBetweenPublishingRN8209` (set into config_RN8209.h) the RN8209 measurements (every 60s per default), or if the difference between the previous current reading and the new reading is more than 0.1A, or if the difference between the previous voltage reading and the new reading is more than 2V.
One reading is done every 0.5s.

`home/OpenMQTTGateway/RN8209toMQTT {"volt":120.34,"current":7.92,"power":954.61}`

### Touch
This sensor is only for ESP32, using the touch sensing peripheral. Up to 10 touch buttons can be defined, linked to 10 ESP32 pins that support touch sensing (GPIOs 0, 2, 4, 12, 13, 14, 15, 27, 32, 33) by defining TOUCH_GPIO, or TOUCH_GPIO_0 through TOUCH_GPIO_9. For example:

`#define TOUCH_GPIO 4`

The default is one sensor on GPIO 4.

When a touch is detected, a message is sent indicating the number of the button ("id"), the fact that a touch button was pressed ("on" is 1) and the value measured by the esp32 ("value").

`home/OpenMQTTGateway/touchToMQTT {"id":0,"on":1,"value":10}`

When the button stops being touched (e.g., the finger is lifted off the button), a message is sent indicating that the button was released ("on" is 0), as well as the duration of the button press in milliseconds ("onDuration").

`home/OpenMQTTGateway/touchToMQTT {"id":0,"on":0,"value":70,"onDuration":320}`
