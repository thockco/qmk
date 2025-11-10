# Thock QMK Firmware (Conundrum)

This is a fork of QMK firmware maintained by Thock.co to support ARM ATSAM-based keyboards, specifically the Conundrum keyboard.

## Building with Docker

### Prerequisites

- Docker installed on your system
- This repository cloned locally

### Build Firmware

To build the Conundrum keyboard firmware:

```bash
./util/docker_build.sh thock/conundrum:default
```

This will:
1. Pull the QMK Docker image (first time only)
2. Compile the firmware
3. Generate `thock_conundrum_default.bin` in the current directory

### Build with Custom Keymap

If you have a custom keymap:

```bash
./util/docker_build.sh thock/conundrum:your_keymap_name
```

### Output

The build process creates a `.bin` file ready to flash to your keyboard:
- **File:** `thock_conundrum_default.bin`
- **Size:** ~46KB

## Flashing

Use [QMK Toolbox](https://github.com/qmk/qmk_toolbox/releases/latest) to flash the `.bin` file to your Conundrum keyboard.

## Notes

- This fork maintains ARM ATSAM SAMD51G18A support removed from official QMK
- The Conundrum keyboard requires this specific fork to build
- Do not attempt to merge with official QMK as it will break compatibility
