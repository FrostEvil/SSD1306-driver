# SSD1306 STM32 Driver

Simple SSD1306 OLED display driver written in C for STM32 using HAL and I2C communication.

The main goal of this project was to better understand:

* framebuffer based rendering
* page addressing mode used by SSD1306
* low level I2C communication
* basic graphics algorithms
* text rendering
* driver architecture in embedded systems

The driver was written and tested on STM32F4 with a 128x64 SSD1306 OLED display.

---

# Features

* I2C communication using STM32 HAL
* framebuffer based rendering
* full screen update
* partial screen update (`UpdateArea`)
* draw pixel
* draw line (Bresenham algorithm)
* draw rectangle
* fill rectangle
* draw circle
* fill screen
* draw single character
* draw string
* cursor based text printing
* newline support
* display contrast control
* display inversion

---

# Project Structure

```text
Core/
├── Inc/
│   ├── ssd1306.h
│   ├── ssd1306_defs.h
│   ├── ssd1306_internal.h
│   ├── ssd1306_font.h
│
├── Src/
│   ├── ssd1306.c
│   ├── ssd1306_lowlevel.c
│   ├── ssd1306_draw.c
│   ├── ssd1306_text.c
│   ├── ssd1306_font.c
```

---

# How It Works

The driver uses a local framebuffer:

```c
uint8_t buffer[1024];
```

Each byte represents a vertical column of 8 pixels.

The framebuffer is modified by drawing functions like:

* `SSD1306_DrawPixel()`
* `SSD1306_DrawLine()`
* `SSD1306_DrawChar()`
* `SSD1306_Print()`

Data is sent to the display only after calling:

```c
SSD1306_UpdateScreen(&ssd);
```

This approach reduces I2C communication and is commonly used in embedded graphics drivers.

---

# Initialization

```c
SSD1306_HandleTypeDef ssd;

ssd.hi2c = &hi2c1;
ssd.address = 0x78;

SSD1306_Init(&ssd);
```

---

# Basic Usage

## Print Text

```c
SSD1306_SetCursor(&ssd, 0, 0);

SSD1306_Print(&ssd, "Hello World!");

SSD1306_UpdateScreen(&ssd);
```

---

## Draw Shapes

```c
SSD1306_DrawRectangle(&ssd, 10, 10, 40, 20, SSD1306_COLOR_WHITE);

SSD1306_DrawLine(&ssd, 0, 0, 127, 63, SSD1306_COLOR_WHITE);

SSD1306_DrawCircle(&ssd, 64, 32, 20, SSD1306_COLOR_WHITE);

SSD1306_UpdateScreen(&ssd);
```

---

## Fill Screen

```c
SSD1306_FillScreen(&ssd, SSD1306_COLOR_WHITE);

SSD1306_UpdateScreen(&ssd);
```

---

# Partial Update

The driver supports partial screen updates using:

```c
SSD1306_UpdateArea()
```

Example:

```c
SSD1306_UpdateArea(&ssd, 0, 0, 40, 16);

SSD1306_Print(&ssd, "TEMP");

SSD1306_UpdateScreen(&ssd);
```

Only the selected display area is sent through I2C.

This reduces transfer size and improves update performance.

---

# Font

The project uses a simple 5x8 ASCII font stored in:

* `ssd1306_font.h`
* `ssd1306_font.c`

Supported characters:

* ASCII 32-126

---

# Notes

* Display resolution: 128x64
* Communication interface: I2C
* Memory addressing mode: Horizontal Addressing Mode
* The driver currently supports one built-in font (5x8)

---

# Future Improvements

Possible future extensions:

* bitmap drawing
* multiple fonts support
* DMA based transfer
* SPI support
* filled circle
* hardware scrolling
* custom font generator support

---

# Tested Hardware

* STM32F4
* SSD1306 128x64 OLED Display
* STM32CubeIDE
* STM32 HAL Library

---

# Why I Made This Project

The purpose of this project was mainly educational.

I wanted to better understand how graphics drivers work internally instead of only using existing libraries.

This project helped me practice:

* embedded C
* framebuffer manipulation
* display communication
* low level debugging
* graphics rendering basics
* driver organization and API design

---

# License

This project is open-source and available for educational purposes.
