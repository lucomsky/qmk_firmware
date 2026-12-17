# Sofle RGB keymap for Vimmer

## Important: `avr-gcc 5.4.0` Compatibility (Left-Half-Only Updates)

The right half is flashed with firmware built using **`avr-gcc 5.4.0`** (`__GNUC__ < 6`). QMK's bit-banged split serial driver (`platforms/avr/drivers/serial.c`) uses different timing adjustments for `__GNUC__ < 6` vs newer compilers, so compiling the left half with a newer `avr-gcc` (e.g., Ubuntu 24.04/26.04 or `ghcr.io/qmk/qmk_cli`) will break split communication with the right half.

Use an Ubuntu 22.04 (`avr-gcc 5.4.0`) Docker container when updating only the left half.

## Building with `avr-gcc 5.4.0` (Docker)

### 1. Build the Docker image (one-time setup)

```bash
docker build -t qmk-ubuntu-22.04 - <<'EOF'
FROM ubuntu:22.04
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc-avr avr-libc binutils-avr make git ca-certificates \
    python3 python3-pip python3-venv \
    && rm -rf /var/lib/apt/lists/*
RUN python3 -m venv /opt/qmk-venv && \
    /opt/qmk-venv/bin/pip install --no-cache-dir qmk
ENV PATH="/opt/qmk-venv/bin:${PATH}"
WORKDIR /qmk_firmware
EOF
```

### 2. Compile the firmware

Run from the root of `qmk_firmware` (remove `.build` first if you previously built with another compiler):

```bash
rm -rf .build
docker run --rm -u "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD":/qmk_firmware qmk-ubuntu-22.04 \
  bash -c "git config --global --add safe.directory /qmk_firmware && make -j4 sofle/rev1:rgb_vimmer"
```

This produces `sofle_rev1_rgb_vimmer.hex` (application flash only, well below the Caterina bootloader at `0x7000`).

### 3. Flash the left half (preserving Caterina bootloader & EEPROM)

Put the left half into the Pro Micro Caterina bootloader (press/double-tap its reset button), then flash over the detected `/dev/ttyACM*` port via `avr109` (which writes only application flash and leaves the Caterina bootloader and EEPROM intact):

```bash
avrdude -p atmega32u4 -c avr109 -P /dev/ttyACM0 -U flash:w:sofle_rev1_rgb_vimmer.hex:i
```

Or wait automatically for the bootloader port to appear:

```bash
before=$(ls /dev/ttyACM* 2>/dev/null | sort || true)
echo "Reset the left half now..."
while :; do
  now=$(ls /dev/ttyACM* 2>/dev/null | sort || true)
  dev=$(comm -13 <(printf "%s\n" "$before" | sed '/^$/d') <(printf "%s\n" "$now" | sed '/^$/d') | head -n 1 || true)
  [ -n "$dev" ] && break
  sleep 0.2
done
sleep 0.3
avrdude -p atmega32u4 -c avr109 -P "$dev" -U flash:w:sofle_rev1_rgb_vimmer.hex:i
```

## Flashing Both Halves (Standard QMK)

If flashing both halves with the same compiler version:

```bash
qmk flash -kb sofle/rev1 -km rgb_vimmer
```
