# Opera GX with Video Encoders

## Why I Made This
Opera GX on Linux often struggles with out-of-the-box media playback and missing hardware video encoder hooks. I built and packaged this custom `.deb` build to fix native codec support and force hardware acceleration pipelines directly, making it fully functional for daily use and streaming without breaking media elements.

## Installation
Grab the latest `.deb` file from the [Releases](../../releases) tab and install it via terminal:

```bash
sudo dpkg -i opera-gx-custom-fixed_amd64.deb
sudo apt-get install -f # fixes any missing dependencies
