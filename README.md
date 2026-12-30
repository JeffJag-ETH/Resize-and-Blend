# Resize-and-Blend by JeffJag
This custom node for ComfyUI allows you to resize and blend two images of different sizes then combine the Image Top over the Image Bottom using various blending modes. Many thanks to WASasquatch for their work on WAS Suite.

## Installation

1. Clone this repository into your `ComfyUI/custom_nodes/` directory:
   ```
   git clone https://github.com/JeffJag-ETH/Resize-and-Blend.git
   ```
2. Install the required dependencies:
   ```
   pip install -r requirements.txt
   ```

## Usage

After installation, the "Resize and Blend" node will be available in the ComfyUI interface under the "image/processing" category.

Use the included workflow json if you wish.

![Resize and Blend example](https://github.com/user-attachments/assets/5d8108fb-6de2-4dad-bab9-d10217928bcb)

## Parameters

- Image_Top: The top image for blending
- Image_Base: The base image for blending
- Resize_Width: Width to resize images to
- Resize_Height: Height to resize images to
- Supersample: Whether to use supersampling
- Resample: Resampling method
- Blending_Mode: The blending mode to use
- Blend_Percentage: The percentage of blending to apply

## Notes

- **Installed before December 30, 2026?** ComfyUI needs a file named `__init__.py` to load this node, but it was originally uploaded as `init.py`. Run `git pull` in the node's folder, or rename the file yourself, then restart ComfyUI.
- The `add` mode currently does a normal blend, not an additive one.
- Only the first image in a batch is processed.

## Example use

Overlay generated noise on a rough image before another model refines it. This gives the next model more texture to work with. Settings to start from: `overlay` mode, `lanczos` resampling, supersampling off, and a blend of 0.11 to 0.16.

## License
MIT License, Copyright (c) 2024 JeffJag. See [LICENSE](LICENSE).

With credit to WAS Node Suite, Copyright (c) 2023 Jordan Thompson (WASasquatch), also under the MIT License.
