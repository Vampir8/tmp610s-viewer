# FNIRSI TMP-610S Viewer

A local web dashboard and transparent OBS overlay for the FNIRSI TMP-610S multimeter over Bluetooth LE.

![Dashboard with simulated voltage, meter controls and chart](docs/dashboard.jpg)

## Web dashboard and OBS overlay

Install Python 3.11 or newer and Git, then install the dependencies from this repository directory. Linux also requires BlueZ.

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe viewer.py
```

On Linux, run `python3 -m venv .venv`, `.venv/bin/python -m pip install -r requirements.txt`, and `.venv/bin/python viewer.py`. Add `--demo` to try the controls with simulated readings, `--port 8766` to change the port, or `--address` to select a meter. The viewer listens on the local computer.

- **[Dashboard](http://127.0.0.1:8765/)** shows the current reading, a dial scaled to the last 60 seconds of readings, and a chart. Changing function or unit starts a new chart series.
- **[OBS overlay](http://127.0.0.1:8765/obs)** shows the reading on a transparent background. In OBS on the same computer, add a **Browser** source with this URL and start with **640 × 220 px**. To show the complete dashboard and chart, use the dashboard URL and **960 × 1050 px** as a starting point.
- **Meter controls** let you select a function and range, toggle HOLD, and set or clear relative measurement (REL). Click **Apply** to send a function or range change. Check the probe jacks and connections before changing the measurement function. Available manual ranges depend on the function.
- **Save and export** adds individual readings to a list in the current tab. **Download CSV** exports the list with UTC timestamps, modes, units, overload flags, and REL state. Download it before closing the tab.

The dashboard and OBS share one BLE connection. Disconnect the FNIRSI phone app and finish any MCP operation before starting the viewer. Stop the viewer with Ctrl+C to use the meter through MCP again. If the dashboard is waiting for data, switch the device to its multimeter screen and release HOLD.

### Dashboard languages

The dashboard defaults to English. Choose **English** or **Polski** in the header. The browser remembers the choice separately for each viewer address. For OBS, append `?lang=en` or `?lang=pl` to the overlay URL to set the language explicitly, for example <http://127.0.0.1:8765/obs?lang=pl>.

To add a language, add a catalog to [viewer/translations.js](viewer/translations.js) using a BCP 47 code such as `de`. Set `name` to the label the language uses for itself and follow the English catalog's keys. Leave placeholders such as `{index}`, `{value}`, and `{unit}` intact. The selector picks up new catalogs automatically and missing strings fall back to English. Mode aliases, BLE units, and CSV column names are shared across languages.

## Related repositories

- [TMP-610S MCP](https://github.com/Vampir8/tmp610s-mcp) for MCP clients and BLE protocol documentation.
- [TMP-610S Arduino library](https://github.com/Vampir8/tmp610s-arduino) for ESP32 projects.
