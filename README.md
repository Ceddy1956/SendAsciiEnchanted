# Send ASCII

Turn a photo, or a built-in scene, into text art you can send. It is a single HTML file that runs in the browser, with no build step or install.

## Run it

Open `send-ascii-final.html` in a current browser.

## Features

- Your own photo or a built-in animated scene, including the Pointillism lily
- Text-art view or original-artwork view
- Editing dock: brightness, contrast, exposure, tone, color, detail, grain and effects
- One-tap looks with a strength slider, Auto enhance and a before/after divider
- Still and animated downloads

Auto enhance and Before / after work on your own photo only.

## Performance

Animations are capped at 60 fps. Actual speed depends on the device and scene; heavy 3D flower scenes may run well below that.

## Python lily

`lilyum.py` is the desktop version of the Pointillism lily. It needs Python 3, NumPy and Pygame.

```sh
pip install numpy pygame
python lilyum.py
```

Space pauses, R restarts and Esc quits. To save one frame at 16 seconds:

```sh
python lilyum.py --frame 16 lily.png
```

## License and credits

The project's own code is under the MIT License (`LICENSE`), except for the parts below, which keep their own terms.

- **Auto enhance** is adapted and simplified from `libpixelfx` (`auto.cpp`) in [PixelFx](https://github.com/keshavbhatt/PixelFx) by Keshav Bhatt, licensed under Apache-2.0 (`LICENSE-APACHE-2.0.txt`). It was rewritten in JavaScript for sRGB images. PixelFx's GPL-licensed app code and presets are not included.
- **3D Bouquet scene:** geometry and shaders from Flower_html by tinus88123-cloud, MIT License.
- **White flower scene:** idea and code © 2026 Sarcastic_Developer, MIT License, ported from White-Flower.
- **Scene artwork:** the artwork used in the built-in scenes is in the public domain, according to the project author. The MIT License does not apply to it, and it can be used freely.

## Post effects

In the dock, press the **Post effects** dock button and choose an effect. There are 70 effects (all but three of the library's 73) from [X-PostProcessing-Library](https://github.com/QianMo/X-PostProcessing-Library) by QianMo, MIT License (`LICENSE-X-PostProcessing.txt`). Shaders were converted to WebGL (version 2, with a version 1 fallback) with glslang and SPIRV-Cross, and defaults, ranges and parameter formulas come from the C# files.

Not included: Color Replace V2 and Rapid Vignette V2 (they need a gradient editor) and Glitch RGB Split V5 (it needs a noise texture that is missing from the library). On browsers with only WebGL 1, eight blur effects are hidden because that version cannot run them. Unity's colour space may differ from the browser's, so colours may not match Unity exactly.
