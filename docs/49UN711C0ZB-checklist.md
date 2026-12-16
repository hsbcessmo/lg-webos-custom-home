# LG 49UN711C0ZB customization checklist

Work top to bottom. Each item points to a section of
[`49UN711C0ZB-guide.md`](49UN711C0ZB-guide.md).
🟢 reversible · 🟡 Dev Mode · 🔴 root / no way back on firmware

## Phase 0: Freeze (do first, about 5 min)
- [x] Note the software version: `General → About this TV` (§0): **`04.64.00`** (May 2026, webOS 5) → SlopBro route (§4.0)
- [ ] Untick **Allow Automatic Updates** (§0) 🔴-critical
- [ ] Optional: DNS-block `snu.lge.com` (§0)
- [ ] Look up the model and firmware on <https://cani.rootmy.tv/> (§4)
- [ ] Give the TV a DHCP reservation on the router: IP `________`

## Phase 1: Picture and sound (about 20 min) 🟢
- [ ] SDR: Expert (Dark/Bright Room) or Cinema, Warm 2/Warm 50, Gamma 2.2, Gamut Auto (§1)
- [ ] Turn off Energy Saving, Eye Comfort, Dynamic Contrast, Super Resolution, NR, TruMotion, AI Picture (§1)
- [ ] HDR: Cinema, Backlight 100, Dynamic Tone Mapping On (§1)
- [ ] Game: Game mode, Instant Game Response On, HDMI Deep Colour On for console/PC ports (§1)
- [ ] PC input: set its icon to **PC** for 4:4:4 (§1)
- [ ] Repeat the settings for each HDMI input and the apps (settings are stored per input) (§1)
- [ ] Sound: Standard/Cinema, AI Sound Pro Off, set Sound Out (ARC/Optical), Simplink On (§2)
- [ ] Check AV Sync with the soundbar (§2)

## Phase 2: Privacy and ads, stock (about 10 min) 🟢
- [ ] User Agreements: untick Viewing Info, Voice, Interest-Based Ads (§3)
- [ ] Live Plus Off (§3)
- [ ] Home Promotion Off, Content Recommendation Off, Home Auto Launch Off (§3)
- [ ] Limit Ad Tracking On / reset Ad ID, if the option exists (§3)
- [ ] Mobile TV On / Turn on via Wi-Fi Off, unless needed (re-enable for SlopBro) (§3)
- [ ] Decide on Quick Start+ (§3): `On / Off`
- [ ] DNS-block the listed telemetry/ad domains, then check the DNS log for breakage (§3)

## Phase 3: Home screen and remote (about 10 min) 🟢
- [ ] Reorder the launcher bar and remove unused apps (§8)
- [ ] Rename inputs and set icons in Input Hub (§8)
- [ ] Assign number-key shortcuts 1–8 (§9)
- [ ] Optional: pair an MR20GA Magic Remote (§9)
- [ ] Screen Saver Promotion Off, if present (§8)

## Phase 4: Root (about 20 min) 🔴
Pick one: **4A (root)** or **4B (Dev Mode, no root)**.

### 4A: Root with SlopBro
- [ ] Warranty and risk accepted; Developer Mode app **not** installed (§4.1)
- [ ] LG Connect Apps / Mobile TV On **On** (§4.1)
- [ ] `python3 slopbro.py --webos-version 5 <TV_IP>`, then accept pairing on the TV (§4.1)
- [ ] If it fails, try `--local-ip`, `--test-server simple`, `--curl-insecure`, `--debug` (§4.1)
- [ ] Homebrew Channel present after reboot (§4.1)
- [ ] HBC settings: SSH On, key added, Telnet Off, init.d On, Block updates On (§4.2)
- [ ] `ssh root@<TV_IP>` works with the key (§4.2)
- [ ] If SlopBro fails, go to 4B (faultmanager/dejavuln are patched on `04.64.00`, §4.0)

### 4B: Developer Mode (no root) 🟡
- [ ] LG developer account plus the Developer Mode app; Dev Mode On, Key Server On (§6)
- [ ] Dev Manager on the PC; TV added (§6)
- [ ] Renewal script scheduled on an always-on box (§6)

## Phase 5: Apps 🟢/🟡
- [ ] Uninstall official YouTube, then install **YouTube AdFree** (§7)
- [ ] Configure YouTube AdFree (green button): SponsorBlock, no Shorts, max quality (§7)
- [ ] Jellyfin / Plex (§7)
- [ ] Optional: Kodi, Moonlight (§7)

## Phase 6: Root customization, this repo (about 1–2 h) 🔴 (4A only)
- [ ] `command -v python3`: `yes / no` (§5.3)
- [ ] List the ad/ACR app IDs on the TV and edit `TARGETS` in `ads/disable_ads.sh` (§5.1)
- [ ] Run `disable_ads.sh`; check that the home screen, live TV and inputs still work (§5.1)
- [ ] Add `init.d/10-disable-ads.sh` and reboot to check it persists (§5.1, `init.d/README.md`)
- [ ] Pull the app list and edit the app IDs and HDMI tiles in `custom_home/index.html` (§5.2)
- [ ] Check `index.html` for JS/CSS newer than Chromium 68 (§5.2)
- [ ] Build and install the launcher IPK; launch it by hand (§5.2)
- [ ] Power-state watcher (python or the `.sh` fallback) running from init.d (§5.3)
- [ ] Home key: capture the code and set up the watcher, **or** map it with lginputhook (§5.3)
- [ ] Test a cold boot and a Quick Start+ resume; check that custom home appears both times (§5.3)
- [ ] Optional: lginputhook remaps, PicCap/Hyperion, custom screensaver (§5.4)

## Phase 7: Lock-in
- [ ] Back up `/media/developer/custom_home` and `/var/lib/webosbrew/init.d` to the PC (§10)
- [ ] Note the HBC failsafe flag path for recovery (§4.2)
- [ ] Rule kept: **no firmware updates** without re-checking CanI.RootMy.TV (§10)
