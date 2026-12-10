# AGENTS.md

Async Python library for controlling iDotMatrix BLE pixel displays (16x16, 32x32, 64x64, 24x48). Fork of
`derkalle4/python3-idotmatrix-library`, reverse engineered from the BLE protocol and its web bluetooth app.

**Repository layout**

- `idotmatrix/` - the library
  - `client.py` - the main entry point, `IDotMatrixClient`
  - `connection_manager.py` - manages the BLE connection and the background heartbeat
  - `transport.py` - the `Transport` protocol and the `BleakTransport` implementation
  - `modules/` - one module per feature (image, gif, text, scoreboard, alarm, ...)
  - `util/` - helpers (e.g. `device_info.py`, `image_utils.py`)
  - `screensize.py` - known screen sizes and the `ScreenSize` enum
  - `tui/` - optional terminal UI
- `tests/` - the test suite, one `*_test.py` per module
- `docs/` - additional documentation (e.g. `DEVICE-PROTOCOL.md`, `INTEGRATION.md`)

**Working agreements**

- Run the test suite with `uv run pytest` before proposing a change.
- Keep the public API stable; the library is used by Home Assistant.
- Document the BLE protocol in `docs/DEVICE-PROTOCOL.md` when you learn something new about it.