# Photon

![Photon](https://cannonkeys.com/cdn/shop/files/DSC02374_82a23576-e93c-4432-8363-b8f5e2d09792.jpg?v=1734719407&width=5000)

The Photon is a wireless keyboard from ai03 Design Studio.  

The Photon has a top-side status LED. By default, it will indicate battery status and connection status.
It will also turn on when charging is active - this can be toggled off if desired.

The Photon also supports an optional encoder module, which is enabled by default in firmware.

ZMK Studio is supported on Photon.

## Building Photon ZMK firmware

```
west build -p -b photon//zmk
```
