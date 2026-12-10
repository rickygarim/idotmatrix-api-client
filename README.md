# idotmatrix-api-client

[![PyPI](https://img.shields.io/pypi/v/idotmatrix-api-client)](https://pypi.org/project/idotmatrix-api-client/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Async Python library for controlling iDotMatrix BLE pixel displays (16x16, 32x32, 64x64, 24x48). Fork of
[`derkalle4/python3-idotmatrix-library`](https://github.com/derkalle4/python3-idotmatrix-library), reverse
engineered from the BLE protocol and its web bluetooth app.

## Installation

```bash
pip install idotmatrix-api-client
```

## Usage

```python
import asyncio
from idotmatrix.client import IDotMatrixClient

async def main():
    async with IDotMatrixClient() as client:
        await client.clear()
        await client.draw_image("image.png")

asyncio.run(main())
```

The library talks to the device over BLE. On Linux, `bleak` needs BlueZ and usually root; see the
[`bleak` docs](https://bleak.readthedocs.io/) for details.

## Home Assistant

There is a [Home Assistant custom integration](https://github.com/markusressel/ha-idotmatrix) built on this
library.

## Terminal UI

The package ships an optional terminal UI (`python -m idotmatrix.tui`) for previewing images and playing with
the device without writing code. It needs extra dependencies, install them with:

```bash
pip install "idotmatrix-api-client[tui]"
```

## Documentation

- [`docs/DEVICE-PROTOCOL.md`](docs/DEVICE-PROTOCOL.md) - notes on the BLE protocol
- [`docs/INTEGRATION.md`](docs/INTEGRATION.md) - how to integrate the library into your own project

## Releases

Releases are cut from the `main` branch; see the [release notes](https://github.com/markusressel/idotmatrix-api-client/releases).

## License

MIT