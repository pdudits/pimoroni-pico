# HUB75 <!-- omit in toc -->

This library can be used with the Interstate 75 and 75W bypasses the use of picographics and can be used for situations where RAM is constrained or for custom display configurations like 2x2 HUB75 panels.

For most cases we recommend using the picographics based module for Interstate 75 and 75W as it contains a lot of helper functions to draw text and shapes, further information on its usage can be found here: [Interstate75](../../modules_py/interstate75.md)

The Interstate 75 library is intended for the Interstate 75 and Interstate 75 W "HUB75" matrix panel driver board.

It can, in theory, be used with your own custom wiring, though custom pin assignments are not supported yet.

- [Notes On PIO \& DMA Limitations](#notes-on-pio--dma-limitations)
- [Getting Started](#getting-started)
  - [FM6216A Panels](#fm6216a-panels)
  - [Setting Colour Order](#setting-colour-order)
  - [Double Buffering](#double-buffering)
- [Quick Reference](#quick-reference)
  - [Set A Pixel](#set-a-pixel)
  - [Update The Display](#update-the-display)
  - [Clear the display](#clear-the-display)
  - [Legacy Pixel API](#legacy-pixel-api)

## Notes On PIO & DMA Limitations

The Hub 75 driver uses the PIO hardware on the RP2040. There are only two PIOs with four state machines each, and hub75 uses one of these (`PIO0`) and two state machines- one for clocking out pixels, and another for latching/lighting a row.

It also uses a DMA channel to supply the row driving PIO with row data.

## Getting Started

Construct a new `Hub75` instance, specifying the width/height of the display and any additional options.

```python
import hub75

WIDTH = 64
HEIGHT = 64

matrix = hub75.Hub75(WIDTH, HEIGHT, stb_invert=True)
```

Use `stb_invert` if you see a missing middle row corruption on the top row.

Start the matrix strip by calling start. This sets up DMA and PIO to drive your panel, pulling rows from the front buffer and refreshing as fast as it can.

```python
matrix.start()
```

### FM6216A Panels

Some panels - based on the FM6126A chips - require a couple of register settings for them to display anything at all. Interstate 75 will set these for you if you specify `panel_type=hub75.PANEL_FM6126A`. Eg:

```python
import hub75

WIDTH = 64
HEIGHT = 64

matrix = hub75.Hub75(WIDTH, HEIGHT, panel_type=hub75.PANEL_FM6126A)
```

### Setting Colour Order

Some hub 75 panels have varying colour orders. A keyword argument is supplied to configure this:

```python
matrix = hub75.Hub75(WIDTH, HEIGHT, color_order=hub75.COLOR_ORDER_RBG)
```

The available orders are defined as constants in `hub75`:

* `COLOR_ORDER_RGB`
* `COLOR_ORDER_RBG`
* `COLOR_ORDER_GRB`
* `COLOR_ORDER_GBR`
* `COLOR_ORDER_BRG`
* `COLOR_ORDER_BGR`

### Double Buffering

By default the driver uses two buffers. You draw into the back buffer, and the display is swapped to it at the start of the next frame. This avoids tearing while you are drawing.

```python
matrix = hub75.Hub75(WIDTH, HEIGHT, double_buffer=True)
```

Pass `double_buffer=False` to use a single buffer. In that mode drawing updates the panel immediately, but you can see tearing if you redraw while the display is being scanned out.

The `Interstate75` helper class defaults to `double_buffer=True`.

## Quick Reference

### Set A Pixel

You can set the colour of a pixel using RGB values.

Set the top left-most LED - `0, 0` - to Purple `255, 0, 255`:

```python
matrix.set_pixel(0, 0, 255, 0, 255)
```

With `double_buffer=True`, call `flip()` (or `present()`) to display the completed frame.

### Update The Display

Call `flip()` after drawing a frame:

```python
matrix.flip()
```

`flip()` swaps the front and back buffers at the next frame boundary and blocks until the swap has happened. `present()` is an alias.

If you are using PicoGraphics, pass the graphics object to `update()` instead:

```python
matrix.update(graphics)
```

### Clear the display

Calling `.clear()` will clear the whole contents of the back buffer.

```python
matrix.clear()
```

### Legacy Pixel API

The older pixel methods are still available:

```python
red = hub75.color(255, 0, 0)
matrix.set_color(0, 0, red)
matrix.set_rgb(0, 0, 255, 0, 255)
matrix.set_hsv(0, 0, 0.0, 1.0, 1.0)
matrix.set_all_color(hub75.color(0, 0, 0))
matrix.set_all_hsv(0.5, 1.0, 1.0)
matrix.set_color_masked(0, 0, 0xffffffff, red)
matrix.flip_and_clear(hub75.color(0, 0, 0))
```

`color()` and `color_hsv()` precompute the packed/gamma-corrected colour value so you can reuse it.