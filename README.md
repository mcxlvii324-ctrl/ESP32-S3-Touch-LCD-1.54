
ESP32-S3 Touch LCD 1.54 - All-in-One Smart Companion

An all-in-one smart desk companion firmware built with LVGL for the Waveshare ESP32-S3-Touch-LCD-1.54 board. It combines a real-time NTP clock with live battery monitoring, local and detailed weather forecasts, an SD card MP3 player, an online web radio streamer, and an automatic SD card photo slideshow.

Demo Video

Check out the firmware in action on YouTube Shorts:
https://youtube.com/shorts/gM4ydcWSUa8?si=oeg3KLRYTkQdEvfH
Watch the demo by searching for ESP32 S3 Touch LCD 1 54 EN (gM4ydcWSUa8) or visiting lcdwizzard.com.

Features & Tabs Overview

The user interface is organized into 5 touch-enabled tabs with a custom Navy Blue & Gold theme:
1. Clock & Battery (Chr)
	• Displays real-time hours, minutes, seconds, and full date synchronized automatically via NTP (pool.ntp.org).
	• Features live calibrated battery percentage monitoring using the ESP32-S3 ADC with noise-smoothing filters and hardware battery latch control (Pin 2 / Q2 MOSFET).
2. Weather Overview (W)
	• Connects to the OpenWeatherMap API to fetch live conditions.
	• Displays current sky condition (Sunny/Clear, Cloudy, Rainy, Stormy, etc.), temperature (°C), and humidity (%).
	• Automatically refreshes every 1 hour.
3. Music Player & Web Radio (M)
	• SD Card MP3 Playback: Automatically scans and plays .mp3 files from the /music folder on your SD card in sequence. Supports Play/Pause toggling.
	• Live Web Radio: Streams live online radio (Radio FFH Berlin by default) over Wi-Fi with a single tap.
	• Volume Control: Includes an interactive touch slider (0 to 10) driving the onboard ES8311 audio codec and power amplifier (PA_CTRL).
4. Photo Slideshow (Ph)
	• Automatically scans the /photo directory on the SD card for .jpg / .jpeg files.
	• Renders images directly to the 240x240 ST7789 display using TJpg_Decoder, cycling every 5 seconds while the tab is active.
5. Detailed Weather (Det)
	• Displays extended meteorological metrics: Barometric Pressure (hPa), Wind Speed converted to the Beaufort scale, and Cardinal Wind Direction (N, NE, E, SE, S, SW, W, NW).

SD Card Setup

To use the offline media features, format a microSD card to FAT32 and create two folders in the root directory:
SD_CARD/
├── music/
│   ├── song1.mp3
│   └── song2.mp3
└── photo/
    ├── image1.jpg
    └── image2.jpg

• Audio: Place .mp3 files inside /music. Hidden macOS files starting with ._ are automatically ignored.
• Photos: Place baseline .jpg or .jpeg images inside /photo. For best performance and fit, resize images to 240x240 pixels.

Configuration & Arduino IDE Setup


1. User Credentials & Location

Before compiling, update your Wi-Fi credentials, OpenWeatherMap API key, and coordinates at the top of the sketch:
cpp
// Wi-Fi & OpenWeatherMap Settings
const char* ssid     = "put your SSID";
const char* password = "your password";
const char* apiKey   = "your open weather apikey";
const char* lat      = "37.9552"; // Your Latitude
const char* lon      = "23.7222"; // Your Longitude


Timezone Adjustment

By default, the NTP time is configured for Greece (GMT+2 with 3600s daylight saving). Adjust these values for your region:
cpp
const long gmtOffset_sec      = 7200;
const int  daylightOffset_sec = 3600;


2. Required Libraries

Ensure the esp32 board package (v3.x recommended) by Espressif Systems is installed, along with:
• lvgl (v9.x compatible APIs used: lv_display_create, lv_button_create)
• Arduino_GFX_Library
• TJpg_Decoder
• TouchDrvCSTXXX (SensorLib)
• ESP32-audioI2S (Audio.h)
• Waveshare es8311 driver files (es8311.h, esp_check.h)

3. Arduino IDE Board Settings

In Tools, configure the exact settings below for the ESP32-S3-Touch-LCD-1.54 (ESP32-S3R8):

Setting	Value
Board
	ESP32S3 Dev Module
USB CDC On Boot
	Enabled (required for Serial Monitor output)
CPU Frequency
	240MHz (WiFi)
Flash Mode
	QIO 80MHz
Flash Size
	16MB (128Mb)
Partition Scheme
	16M Flash (3MB APP/9.9MB FATFS) (or Huge APP (3MB No OTA/1MB SPIFFS))
PSRAM
	OPI PSRAM
Upload Mode
	UART0 / Hardware CDC

3. Arduino IDE Board SettingsΕξαγωγή στα Υπολογιστικά φύλλα
Flashing Tip: If the board fails to enter upload mode automatically, hold the BOOT button, press and release RESET, then release BOOT before clicking Upload.

Hardware Pinout Reference (ESP32-S3-Touch-LCD-1.54)


Peripheral	Pin Assignments
Display (ST7789 SPI)
	DC: 45, CS: 21, SCK: 38, MOSI: 39, RST: 40, Backlight (PWM): 46
Touch (CST816 I2C)
	SDA: 42, SCL: 41, IRQ: 48, RST: 47
Audio Codec (ES8311)
	MCLK: 8, BCLK: 9, DOUT: 12, LRC: 10, PA Enable: 7
SD Card (SD_MMC)
	CLK: 16, CMD: 15, D0: 17, D1: 18, D2: 13, D3: 14
Power & Battery
	Battery Latch (Q2 MOSFET): 2, Battery ADC: 1

Hardware Pinout Reference (ESP32-S3-Touch-LCD-1.54)

Credits

Created by MCXLVII with special thanks to GEMINI GIRL.
