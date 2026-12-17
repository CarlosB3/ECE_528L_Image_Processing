# ECE 528/L - Robotics and Embedded Systems with Lab
**CSU Northridge**

**Department of Electrical and Computer Engineering**

## Image Processing Lab
The Image Processing lab interfaces with the following:

* User LEDs and push buttons of the TI MSP432 LaunchPad
* Adafruit 1.8" Color TFT LCD Display with microSD Card Breakout - ST7735R - [Product Link](https://www.adafruit.com/product/358)

The `img` folder contains the source images (`cat.jpg` and `pikachu.png`). They were converted to the
`cat` and `pikachu` arrays in the CCS project using `tools/image_to_st7735.py`.

## Hardware Connections

| LCD Pin | Signal | MSP432 Connection |
|---|---|---|
| 1 | GND | GND |
| 2 | VCC | 3.3V |
| 3 | RESET | P9.3 |
| 4 | D/C | P9.6 |
| 5 | CARD_CS | Not Connected |
| 6 | TFT_CS | P9.4 |
| 7 | MOSI | P9.7 |
| 8 | SCK | P9.5 |
| 9 | MISO | Not Connected |
| 10 | LITE | 3.3V |

## SPI Configuration

| Parameter | Configuration |
|---|---|
| Module | eUSCI_A3 |
| SPI Mode | Mode 0 |
| Clock Polarity (CPOL) | 0 |
| Clock Phase (CPHA) | 0 |
| UCCKPH | 1 |
| UCCKPL | 0 |
| Clock Source | SMCLK |
| SMCLK Frequency | 12 MHz |
| Clock Divider | 3 |
| SCLK Frequency | 4 MHz |
| Bit Order | MSB First |
| Data Length | 8 bits |
| Chip Select | Active Low |

## Lab 6 Procedure

The MSP432 LaunchPad was connected to the ST7735R LCD using SPI communication. The provided program was built and loaded onto the MSP432 using Code Composer Studio.

### LCD Tests

The program performs three initial tests to verify the LCD functionality.

| Test | Description |
|---|---|
| Character Test | Displays characters in different sizes and colors |
| Graphics Test | Displays a cubic and linear function |
| Shapes Test | Displays color bars, lines, circles, and rectangles |

Each test is displayed for approximately three seconds before the main image processing demonstration begins.

## Task 6.1 - Cycling Through Multiple Images

The main function was modified to cycle between the Cat and Pikachu image using the onboard push buttons.

| Button | Pin | Function | LED1 |
|---|---|---|---|
| S1 | P1.1 | Display the next original image | OFF |
| S2 | P1.4 | Display the edge-detected image | ON |

### Implementation

An array of pointers was created to store the addresses of both original images. The current_image variable tracks the selected image. When S1 is pressed, the image index increments and wraps around using modulo. When S2 is pressed, the Edge_Detection_Sobel() function applies the Sobel edge detection algorithm to the selected image. A shared edge_image buffer is used to reduce SRAM usage. The buffer requires 36,352 bytes of memory. The previous button status is stored to prevent continuous image cycling when a button is held down.

## Task 6.2 - Displaying Your Name and Favorite Color

The Display_Name_And_Color() function was implemented to display my name on a white background in the top half of the LCD and my favorite color in the bottom half.

| Parameter | Value |
|---|---|
| First Name | Carlos |
| Last Name | Bautista |
| Text Color | Black |
| Text Size | 2 |
| Background Color | White |
| Favorite Color | Dark Blue |
| RGB Value | (33, 78, 141) |

### Screen Selection

The showing variable tracks the current screen displayed on the LCD.

| Screen State | Value |
|---|---|
| SHOWING_ORIGINAL | 0 |
| SHOWING_EDGES | 1 |
| SHOWING_NAME_COLOR | 2 |

The first S2 press displays the edge-detected image. The second S2 press displays the name and favorite color screen. Additional S2 presses alternate between these two screens. Pressing S1 advances to the next original image and resets the screen state.

## Results

Both Task 6.1 and Task 6.2 were implemented and tested on the MSP432 LaunchPad.

The program successfully cycles between the Cat and Pikachu images, applies Sobel edge detection, and displays my name and favorite color. The onboard LED1 correctly indicates the selected display state.

## References

- [MSP432P4xx Technical Reference Manual](https://web.archive.org/web/20200402132841/http:/www.ti.com/lit/ug/slau356i/slau356i.pdf)
- [Adafruit 1.8-inch TFT LCD Display](https://www.adafruit.com/product/358)
- [MSP432P401R SimpleLink Microcontroller LaunchPad Development Kit User's Guide](https://docs.rs-online.com/3934/A700000006811369.pdf)
- [MSP432P401R Datasheet](https://www.ti.com/lit/ds/slas826e/slas826e.pdf)
- [Robot Systems Learning Kit (TI-RSLK) User Guide]([https://docs.rs-online.com/3934/A700000006811369.pdf](https://www.ti.com/lit/ml/sekp166/sekp166.pdf?ts=1797470740602))
- [ST7735R Datasheet]([https://www.ti.com/lit/ds/slas826e/slas826e.pdf](https://cdn-shop.adafruit.com/datasheets/ST7735R_V0.2.pdf))
- ECE 528/L Lab 6 - Image Processing
