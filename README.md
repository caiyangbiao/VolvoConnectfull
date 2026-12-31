# Volvo Connect Full

A Homebrew repository for Volvo Sensus IHU 3.2 head units.

**Volvo Connect Full is a merged, localized version of two open-source apps:
CarPlay Full by nis057489 and Lysview by Zephyre195** — Lysview's dashboard,
weather, browser, Android Auto and car pages, combined with CarPlay Full's
fullscreen pinch-to-zoom CarPlay and driver-display (DIM) map, then localized
for the United States (US weather in °F, US town search, real per-station fuel
prices from WEX Connect with grade choice, price/distance sorting and
3 / 5 / 10 / 15 mile radius) with an English / 中文 interface language switch
and a Day / Night / Auto appearance switch in Settings.

**Volvo Connect Full 是 CarPlay Full（nis057489）与 Lysview（Zephyre195）
两个开源应用的合并本地化版本**：Lysview 的仪表盘、天气、浏览器、Android Auto
和车辆页面，加上 CarPlay Full 的全屏双指缩放 CarPlay 和仪表盘（DIM）地图，
并针对美国本地化（华氏度天气、美国城市搜索、WEX Connect 实时油价，
可选油品等级、按价格/距离排序、3/5/10/15 英里半径），
设置里可切换 English / 中文 界面语言和日间/夜间/自动模式。

Install: open **Homebrew** in the car, then **Repositories**, **Add repository**,
and type this repository's name (`caiyangbiao/VolvoConnectfull`). Uninstall
other CarPlay apps first — only one can run. Unofficial software, not
affiliated with Volvo or Apple; install at your own risk.

## Changelog / 变动日记

### 0.4.1 — 2026-12-31
- Fix Chinese showing as boxes: the bundled CJK subset font was CFF-outline
  OpenType, which the unit's old Qt/GDI cannot load; converted to TrueType
  (glyf) outlines and added system CJK font fallbacks. Same app ID
  `0x000000F0`, in-place upgrade, settings kept. / 修复中文乱码框框：内置
  中文字体由 CFF 轮廓转换为 TrueType 轮廓，并增加系统中文字体回退；
  同 app ID 原地升级，设置保留。

### 0.4.0 — 2026-12-31
- New app ID `0x000000F0` (checked unused across the SPAppstore ecosystem);
  installs as a separate app — uninstall the old version first, settings do
  not carry over. / 更换为未使用过的新 app ID，旧版请先卸载，设置不保留。
- English / 中文 interface language switch in Settings, with a bundled subset
  Noto Sans CJK SC font so Chinese renders correctly. / 设置中新增中英文切换，
  内置中文字体子集。
- Day / Night / Auto appearance switch in Settings. / 设置中新增日间/夜间/自动切换。
- Font-color visibility pass: darker day-mode green/amber, brighter night
  secondary text, fixed alarm-dot contrast. / 字体颜色可见度优化。
- Browser News shortcut now AP News. / 浏览器新闻改为 AP News。

### 0.3.1 — 2026-12-30
- New standard-range app ID `0x000000E6` so Homebrew installs it as its own
  app with the Volvo icon (the shared LysviewF ID left the old icon cached).
- Volvo icon enlarged to fill the tile; every icon asset replaced.

### 0.3.0 — 2026-12-30
- First merged release: LysviewF dashboard fixed with the working WEX Connect
  per-station fuel prices (grade choice, price/distance sorting,
  3 / 5 / 10 / 15 mile radius), renamed Volvo Connect Full with a Volvo
  CarPlay-style icon.

## Credits

This app is a merge and localization of other people's open-source work.
All credit for the original work belongs to its authors:

- **Lysview** by **Zephyre195** (Lystic317) —
  https://github.com/Lystic317/lysviewv2.0 — dashboard, fullscreen
  CarPlay/Android Auto, browser, weather, car pages.
- **CarPlay Full (Sensus Fullscreen CarPlay)** and **Sensus CarPlay Core**
  by **nis057489** —
  https://github.com/nis057489/Sensus_Fullscreen_Carplay and
  https://github.com/nis057489/Sensus-CarPlay-Core — pinch-to-zoom and the
  driver-display map.
- **Homebrew / SPAppstore** by **aaayd** —
  https://github.com/aaayd/SPAppstore — the app installer this repository
  is for, and `repo-tool.py`.
- Weather data by [Open-Meteo](https://open-meteo.com/) (CC BY 4.0).
  Fuel prices via the WEX Connect guest service; station/state-average
  fallback data from GasStationAtlas and EnerStats (EIA data, CC BY 4.0).
- Chinese font: subset of Noto Sans CJK SC (Google), SIL Open Font License 1.1.

## License

GPL-2.0, following Lysview and CarPlay Core. License texts for all bundled
components are inside the package under `licenses/`. Corresponding source
for the merge is available from the repository owner on request / in the
linked upstream projects above.
