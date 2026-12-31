# Volvo Connect Full

A Homebrew repository for Volvo Sensus IHU 3.2 head units.

**Volvo Connect Full 0.3.1** — dashboard with fullscreen pinch-to-zoom CarPlay,
driver-display (DIM) map, US weather, and real per-station fuel prices from
WEX Connect with grade choice (Regular / Midgrade / Premium / Diesel),
price/distance sorting and 3 / 5 / 10 / 15 mile radius.

Install: open **Homebrew** in the car, then **Repositories**, **Add repository**,
and type this repository's name (`caiyangbiao/VolvoConnectFull`). Uninstall other CarPlay apps
first — only one can run. Unofficial software, not affiliated with Volvo or
Apple; install at your own risk.

## Credits

This app is a merge and US localization of other people's open-source work.
All credit for the original work belongs to its authors:

- **Lysview** by **Zephyre195** (Lystic317) —
  https://github.com/Lystic317/lysviewv2.0 — dashboard, fullscreen
  CarPlay/Android Auto, browser, weather, car pages.
- **Sensus Fullscreen CarPlay** and **Sensus CarPlay Core** by **nis057489** —
  https://github.com/nis057489/Sensus_Fullscreen_Carplay and
  https://github.com/nis057489/Sensus-CarPlay-Core — pinch-to-zoom and the
  driver-display map.
- **Homebrew / SPAppstore** by **aaayd** —
  https://github.com/aaayd/SPAppstore — the app installer this repository
  is for, and `repo-tool.py`.
- Weather data by [Open-Meteo](https://open-meteo.com/) (CC BY 4.0).
  Fuel prices via the WEX Connect guest service; station/state-average
  fallback data from GasStationAtlas and EnerStats (EIA data, CC BY 4.0).

## License

GPL-2.0, following Lysview and CarPlay Core. License texts for all bundled
components are inside the package under `licenses/`. Corresponding source
for the merge is available from the repository owner on request / in the
linked upstream projects above.
