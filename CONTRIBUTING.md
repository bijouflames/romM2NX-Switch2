# Contributing to romM2NX

Thanks for your interest! A few notes to keep things smooth.

## Scope

romM2NX is a client for your **own** RomM server. Please keep issues and pull
requests within that line — nothing that distributes games or other
copyrighted content.

## Building

See **Build it yourself** in the [README](README.md). You'll need the
devkitPro toolchain plus the Ounce / Switch 2 devkit (`libounce` /
`switch2_rules`), then:

```sh
export DEVKITPRO=/opt/devkitpro
cd romm
make clean && make
```

The app is a single C file, `source/main.c`, using libnx, EGL/GLES, stb and
cJSON. No build system beyond the Makefile.

## Pull requests

- Keep changes focused and describe what you tested on-device.
- Match the existing style in `main.c` (it's deliberately one file).
- If you touch saving/loading of settings, remember `config.ini` is read by
  older builds too — add new keys, don't repurpose old ones.

## Reporting bugs

Open an issue with your console/firmware, the romM2NX version (shown in the
bottom-left of the Settings tab), what you did, and what happened. Logs from
`sdmc:/switch/romm/` help a lot.
