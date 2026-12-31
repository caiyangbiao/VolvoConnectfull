# Volvo Connect Full

> **⚠️ 0.5.x withdrawn (2026-12-31):** 0.5.0/0.5.1 do not work (black
> CarPlay tile) and have been removed. Current version is **0.4.2** —
> 0.4.1 with only the CarPlay core updated; the Vehicle Status page is
> not included. 0.4.2 upgrades over both 0.4.1 and the withdrawn 0.5.1.
>
> **⚠️ 0.5.x 已下架（2026-12-31）：** 0.5.0/0.5.1 不能用（CarPlay tile
> 黑屏），已移除。当前版本为 **0.4.2**——0.4.1 只更新 CarPlay 内核，
> 不含车况总览页。0.4.2 可直接覆盖 0.4.1 和已下架的 0.5.1。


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


## Volvo Connect S — moved to its own repo

Volvo Connect S (klusekP/SensusCarPlay core) now lives in
[caiyangbiao/VolvoConnectS](https://github.com/caiyangbiao/VolvoConnectS) —
add that repository in Homebrew to install S. This repo ships Full only.
S 版已迁至独立 repo caiyangbiao/VolvoConnectS，本 repo 只发布 Full。

## Volvo Connect S (0.5.1S) — history

From 0.5.1 this repository ships **two packages in every release**:

- **Volvo Connect Full 0.5.1** (`0x000000F0`) — Lysview shell + nis057489
  CarPlay Core, as before.
- **Volvo Connect S 0.5.1S** (`0x000000F1`, new app ID) — a separate app whose
  CarPlay receiver core comes from **klusekP/SensusCarPlay**
  (https://github.com/klusekP/SensusCarPlay, source:
  https://github.com/klusekP/SensusCarPlay-Source, GPL-3.0, based on LIVI by
  Lasse Heitgres). It is an independent CarPlay receiver (not the car's own
  CarPlay enlarged): full centre screen 748×856, driver-display map 640×480,
  **pinch-to-zoom** (two-finger touch since klusekP 1.0.14), music/Siri/calls.
  IHU 3.2 only, wired only (wireless not working yet), beta — tried in few
  cars. Manual Connect/Stop flow. It does **not** include the Lysview
  dashboard / WEX fuel / Vehicle Status page in this first S build.

Install only one CarPlay app at a time: uninstall the other (and Lysview /
CarPlay Full / SensusCarPlay) first — they conflict. S installs as its own
app; settings do not carry over.

**Volvo Connect S 0.5.1S** 是单独的第二个安装包，CarPlay 内核来自
**klusekP/SensusCarPlay**（独立接收器，非放大原车 CarPlay）：全屏
748×856、仪表盘地图 640×480、**双指缩放**。仅 IHU 3.2、仅有线、beta，
需手动 Connect/Stop。首个 S 版不含 Lysview 仪表盘/WEX 油价/车况总览。
两个 CarPlay app 不能同时装，装 S 前先卸载另一个。

## Changelog / 变动日记

### 0.4.2 — 2026-12-31
- CarPlay core only: based on 0.4.1, updated to nis057489's rewritten
  CarPlay Core (Sensus-CarPlay-Core @ 378594a, CarPlay Full 0.8.1): DIM
  map fixes (0F5D5C05, wireless adapters), two-finger zoom without slide,
  long-swipe fix, ~6 ms faster decode. Our size choice (full / car's own,
  remembered) ported. QML and everything else unchanged from 0.4.1; the
  0.5.0 Vehicle Status page is NOT included (0.5.x withdrawn, black tile).
  Credits: nis057489 (core), Zephyre195 (Lysview shell).
  / 只更新 CarPlay 内核：以 0.4.1 为底，更新到 nis057489 重写版
  CarPlay Core（DIM 修复、双指缩放去滑动、长滑修复、解码更快）。
  QML 与其他功能与 0.4.1 完全一致；不含 0.5.0 车况总览页
  （0.5.x 已下架，tile 黑屏）。感谢 nis057489 与 Zephyre195。

### 0.5.1 / 0.5.1S — 2026-12-31 (withdrawn / 已下架)
- NEW: Volvo Connect S 0.5.1S (new app ID `0x000000F1`), CarPlay core from
  klusekP/SensusCarPlay @ 2f72a7c (1.0.20-beta): independent receiver, DIM
  map, pinch-to-zoom, IHU 3.2 wired beta. Credit: klusekP.
  / 新增 Volvo Connect S 0.5.1S（新 ID），内核来自 klusekP/SensusCarPlay，
  双指缩放、仪表盘地图，仅 IHU 3.2 有线 beta。感谢 klusekP。
- Future releases ship both packages (Full + S) in one release.
  / 以后每次更新同一 release 含两种安装包。
- CarPlay Core updated to nis057489's rewritten core (Sensus-CarPlay-Core @ 378594a,
  CarPlay Full 0.8.1): DIM map fixes (0F5D5C05, wireless adapters), two-finger zoom
  without slide, long-swipe fix, ~6 ms faster decode, DIM content options in core.
  Our size choice (full / car's own, remembered) ported to the new core.
- Lysview upstream (Zephyre195 @ 811669f, 2.1.0) checked: DIM removal NOT taken,
  we keep the DIM map; no other code changes to take.
- Everything else unchanged from 0.5.0. Credits: Zephyre195, nis057489.
- 更新 CarPlay Core 到 nis057489 重写版（DIM/双指/解码修复）；Lysview 上游
  移除 DIM 不跟随；其余与 0.5.0 一致。感谢 Zephyre195 与 nis057489。

### 0.5.0 — 2026-12-31
- New Vehicle Status （车况总览） page: top-view car (90% size, centred) for
  9 Volvo models, black at night / white by day, door+glass swing animation,
  window outlines, sunroof slide with yellow frame, tailgate, tire labels by
  the wheels, Open list overlay, EN/中文. Door/window/roof/boot and tyre
  warnings are the car's real calibration-relative signals; psi numbers and
  seatbelt states have no signal on the unit and appear only in Demo mode
  (all five seats). Same app ID `0x000000F0`, in-place upgrade.
  / 新增车况总览页面：9 款车型俯视图（90% 大小居中，夜间黑车/日间白车）、
  车门+玻璃旋转动画、车窗描边、天窗滑动黄框、尾门、车轮旁胎压标签、
  Open 浮层。门窗/天窗/尾门/轮胎警告为车辆真实信号（校准相对）；
  胎压数值与安全带无信号，仅演示模式显示（五个座位）。同 ID 原地升级。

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
- **SensusCarPlay** by **klusekP** —
  https://github.com/klusekP/SensusCarPlay (source:
  https://github.com/klusekP/SensusCarPlay-Source) — the independent
  CarPlay receiver core used by Volvo Connect S (GPL-3.0, based on LIVI by
  Lasse Heitgres).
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
