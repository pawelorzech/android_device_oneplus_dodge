# Plan optymalizacji i integracji aplikacji stockowych — `dodge` (OnePlus 13)

Notatka robocza dotycząca device tree `device/oneplus/dodge`. Bazuje na przeglądzie
stanu repo na branchu `claude/optimize-performance-apps-Wg93y`. Większość ciężkiej
logiki SoC siedzi w `device/oneplus/sm8750-common`, ten dokument koncentruje się
na zmianach możliwych do wdrożenia w samym `dodge`.

## Stan obecny

- SoC: Snapdragon 8 Elite (sm8750), super partition 13.3 GB.
- `device.mk` dorzuca tylko: `KeyHandler`, `tri-state-key-calibrate`, `OplusLtpo`,
  `OplusEsimSwitcher`, `OplusEuicc`, `vendor.lineage.powershare-service.oplus`
  oraz overlaye RRO.
- `vendor.prop` (17 linii), `odm.prop` (14), `system_ext.prop` (2) — brak
  jakichkolwiek właściwości wydajnościowych.
- `proprietary-files.txt`: 1604 wpisy, ale wyłącznie blobs (audio/camera/sensors/
  firmware). Jedyny APK w drzewie to `EuiccGoogle.apk` (PRESIGNED).
- Touch HAL: `ENABLE_HTPR=false` w `device.mk:79`.
- Brak `WITH_DEXPREOPT`, brak `init.*.rc` device-specific, brak konfiguracji ZRAM.

## Optymalizacja / przyspieszenie

### 1. Właściwości wydajnościowe (najwięcej zysku, zero ryzyka)

Do `vendor.prop` / `system_ext.prop` (dobierając miejsce wg partycji docelowej):

- Dalvik heap pod 12–24 GB RAM: `dalvik.vm.heapstartsize`, `heapgrowthlimit`,
  `heapsize`, `heapminfree`, `heapmaxfree`, `heaptargetutilization`. OOS używa
  m.in. `heapsize=512m`, `heapmaxfree=32m`.
- Blur i SurfaceFlinger pod LTPO 1–120 Hz:
  - `ro.surface_flinger.supports_background_blur=1`
  - `ro.sf.blurs_are_expensive=0`
  - `debug.sf.disable_backpressure=1`, `debug.sf.enable_gl_backpressure=1`
  - `ro.surface_flinger.set_idle_timer_ms`, `set_touch_timer_ms`,
    `set_display_power_timer_ms`
- ActivityManager / LMK: `ro.vendor.qti.sys.fw.bservice_enable=true`,
  `ro.lmk.*` zgodnie z profilem high-end.
- Audio: `ro.config.media_vol_steps=30`, `ro.config.vc_call_vol_steps=10`.
- Szybsze starty appek: `persist.sys.usap_pool_enabled=true`,
  `dalvik.vm.usap_pool_enabled=true`, `dalvik.vm.madvise.vdexfile.size`,
  `madvise.odexfile.size`, `madvise.artfile.size`.
- Ewentualnie readahead via `iorapd` jeśli kernel wspiera.

### 2. Touch — High Touch Poll Rate

`device.mk:79` ma `ENABLE_HTPR=false`. OnePlus 13 wspiera 2160 Hz instant touch
sampling. Sprawdzić czy `sm8750-common` ma odpowiedni HAL i przełączyć na
`true` — wymierny zysk w grach.

### 3. Power profile

Zweryfikować `overlay/OPlusFrameworksResTarget/res/xml/power_profile.xml` względem
realnych liczb z OOS 16 dla 8 Elite. Wpływa na statystyki baterii i decyzje
schedulera (`cpu.active`, `cpu.cluster.X.cores`, `cpu.cluster.X.speeds`).

### 4. Dexopt / preopt

Brak `PRODUCT_DEXPREOPT_*`. Przy super partition 13.3 GB warto włączyć:

```
WITH_DEXPREOPT := true
WITH_DEXPREOPT_BOOT_IMG_AND_SYSTEM_SERVER_ONLY := false
```

Plus profile z `art-profiles/` dla najczęściej używanych pakietów. Skraca cold
start aplikacji systemowych po pierwszym boocie.

### 5. ZRAM / pamięć

Brak deklaracji rozmiaru i algorytmu. Kandydaci:

- `BOARD_USES_GENERIC_KERNEL_IMAGE`
- `TARGET_USES_LZ4` lub zstd
- `vm.swappiness` w `init.*.rc`
- ZRAM size proporcjonalny do `MemTotal` (typowo 50–100% RAM dla high-endów).

### 6. Init / fstab tweaks

Brak `init.dodge.rc` / `init.performance.rc`. Kandydaci na zmiany:

- Boot animation
- Ramdisk readahead
- `wait` na partycjach w fstab dla szybszego first-stage-mount

## Aplikacje closed-source ze stockowego ROM

Obecnie tylko `EuiccGoogle.apk`. Z OOS 16 dla OnePlus 13 (CPH2653, build
referencyjny `16.0.5.703(EX01)`) warto rozważyć:

- **OplusCamera** — natywne biblioteki AIGC (`libOPAlgoCamAIGCFace.so`,
  `libQnnHtp.so`, modele `blurDet_sm8750.bin`, `faceSeg_sm8750.bin`,
  `gfpgan1024_sm8750.bin`, `noise200.bin`) **są już kopiowane** przez
  `proprietary-files.txt`, ale bez APK są martwym ładunkiem. **Największy
  zysk jakościowy.**
- **OplusGallery** — edytor AI, magic eraser.
- **OplusGameSpace** + `OplusGameSpaceUI` + `OplusGamesService` — performance
  mode gating, FPS overlay, touch boost.
- **OplusShelf** / **OplusSmartDrive** — Smart Sidebar / floating windows.
- **OplusBreeno** — assistant (część offline).
- **OplusZenMode** / **OplusRelaxApp**.
- **OplusSoundRecorder** — używa już kopiowanych `oprec_audrec_*` blobs
  (~dziesiątki MB). Bez aplikacji to dead weight.
- **OplusWeather** + provider.
- **OplusNotes**, **OplusFileManager**, **OplusCalculator**.
- **OplusAOD** — Always-on Display ze stockowymi stylami.
- **OplusUSBOTGFunction**, **OplusOShare** — NFC + WiFi Direct sharing.

### Procedura integracji każdej aplikacji

1. Dopisać do `proprietary-files.txt` z flagą `;PRESIGNED`.
2. Wyciągnąć podpisany APK przez `extract-files.py` z dumpu OOS.
3. Dodać pakiet do `PRODUCT_PACKAGES` w `device.mk`.
4. Często trzeba też pociągnąć:
   - biblioteki `priv-app/.../lib/arm64/*`
   - `system_ext/etc/permissions/privapp-permissions-*.xml`
   - ewentualne overlaye RRO i `default-permissions-*.xml`.

## Rekomendowana kolejność (najwięcej zysku, najmniej ryzyka)

1. Tuning właściwości (dalvik heap, blur, SurfaceFlinger, USAP) — godziny pracy,
   zerowe ryzyko regresji.
2. Włączenie HTPR (jeśli wspierane przez common HAL) — jednoliniowa zmiana.
3. `WITH_DEXPREOPT := true` + speed profile dla system serverów.
4. Integracja `OplusCamera.apk` — odblokowuje już wgrywane modele AIGC.
5. Dalsze stockowe aplikacje wg priorytetu użytkownika (Gallery, GameSpace,
   SoundRecorder).
