# LG 49UN711C0ZB: start-to-finish customization guide

Target: **LG 49UN711C0ZB** (UN71 series, 2020, EU/UK). 49" 4K IPS LCD, 60 Hz,
edge-lit with no local dimming, HDMI 2.0, **webOS 5.x** (firmware `05.xx.xx`).
Status as of **December 2026**. Companion checklist:
[`49UN711C0ZB-checklist.md`](49UN711C0ZB-checklist.md).

The rest of this repo was built on a webOS 9 TV. Section 7 lists what changes
for webOS 5.

> **Risk levels used below**
> 🟢 Stock settings, fully reversible · 🟡 Developer Mode / sideloading, low risk ·
> 🔴 Root, which voids the warranty and can be closed off for good by a firmware update

---

## 0. Before anything: freeze firmware 🔴-critical

LG has already patched the older root exploits on recent webOS 5 firmware
(details in §4). **SlopBro**, the current exploit, still works on webOS 4 to 9.
LG fixed it on webOS 10 and 11 around 2026-10-10 and may well backport that
fix to webOS 5. Any update you install from now on can remove the option to
root.

1. `Settings → All Settings → General → About this TV`: write down the
   **software version** (e.g. `05.xx.xx`) and the **webOS TV version**.
2. In the same screen, **untick "Allow Automatic Updates"**.
3. Optional and stronger: on your router, Pi-hole or NextDNS, block
   `snu.lge.com` (firmware update server). Leave `lgtvsdp.com` and
   `lgappstv.com` alone, because blocking them breaks the LG Content Store
   and app updates. If the TV clock drifts, see `--curl-insecure` in §4.
4. Leave **NSU Mode** in the service menu alone. It pulls pre-release
   firmware.

If you never intend to root, skip this step and stay updated for security
fixes instead. (An unverified October 2026 report described LG remote code
execution through port 3001 on webOS 7.5. Firmware updates are the actual fix.)

---

## 1. Picture settings 🟢

Panel facts drive the choices: an IPS panel gives about 1000:1 contrast
(greyish blacks, wide viewing angle), peak brightness is around 300 nits, and
there is no local dimming. HDR mostly gets you wide-colour metadata, not
highlights. Settings live in `Settings → Picture → Picture Mode Settings`.
Set each one per input (HDMI 1, HDMI 2, apps) because webOS stores them per
input and per SDR/HDR mode.

| Setting | SDR (films/TV) | HDR10 / HLG | Game (PC/console) |
|---|---|---|---|
| Picture Mode | **Expert (Dark Room)** at night, **Expert (Bright Room)** in daytime. Use **Cinema** if Expert isn't listed | **Cinema** (HDR) | **Game Optimiser / Game** |
| Backlight (OLED Light slot) | 35–50 for a dark room, 70–90 for a bright one | **100** | To taste |
| Contrast | 85 | 100 | 85 |
| Brightness | 50 (check on a black-level pattern) | 50 | 50 |
| Sharpness | 0–10 | 0–10 | 0 |
| Colour | 50 | 50 | 50 |
| Tint | 0 | 0 | 0 |
| Colour Gamut | **Auto** (stays on Rec.709 for SDR, no oversaturation) | Auto / Wide | Auto |
| Gamma | **2.2** (BT.1886 in a dark room) | — | 2.2 |
| Colour Temperature | **Warm 2** (or **Warm 50** if the menu shows a slider) | same | same |
| Dynamic Contrast | Off | Off | Off |
| Dynamic Tone Mapping | — | **On**, because this panel can't reach 1000-nit masters without it | On |
| Super Resolution | Off (Low for SD sources) | Off | Off |
| Noise Reduction / MPEG NR | Off (Low for bad SD/broadcast) | Off | Off |
| Smooth Gradation | Low | Low | Off |
| Black Level (HDMI) | **Auto**, or match the source: Low = limited, High = full RGB | Auto | Match console/PC |
| TruMotion | **Off** (or *User*, De-Judder 1–3 if 24p judder bothers you) | Off | Off |
| Energy Saving / Eye Comfort | **Off** (both crush or tint the picture) | Off | Off |
| AI Picture / AI Brightness | Off | Off | Off |

Other picture items:
- `Picture → Additional Settings → Instant Game Response` (ALLM) set to
  **On**, so the TV switches to low-latency mode on its own when a console
  asks for it.
- **HDMI ULTRA HD Deep Colour** set to **On** for every 4K60 HDR / 4:4:4
  source (`Settings → General → Devices → HDMI Settings`). Leave it off only
  for old devices that refuse to handshake.
- PC use: rename the input's icon to **PC** (`Home → Input Hub →` icon) to
  get 4:4:4 chroma, which makes text sharper.
- A real calibration: the 2-point white balance in `Expert Controls → White
  Balance` is worth it only if you own a colorimeter (e.g. with
  [DisplayCAL](https://displaycal.net/) or HCFR). Leave it otherwise.
- Do not copy calibration numbers taken from another unit. Panel variance
  makes them useless.

---

## 2. Sound settings 🟢

The built-in speakers are 20 W, 2.0 channels, and downfiring.

- `Sound → Sound Mode Settings → Sound Mode`: **Standard** or **Cinema**.
  **AI Sound Pro** off. It pumps up dialogue but squashes dynamics.
- **Auto Volume**: off for films, on for broadcast TV with loud adverts.
- **Balance / Equaliser**: flat, then adjust only if the room is boomy.
- **Sound Out**: `HDMI ARC` for a soundbar (connect to the ARC-labelled HDMI
  port; this model has ARC, not eARC, so no lossless Atmos) or `Optical`.
  Turn **Simplink (HDMI-CEC)** on so one remote controls the volume.
- **Digital Sound Out**: **Auto**/Passthrough when a soundbar decodes DD/DTS,
  **PCM** for a dumb DAC.
- **AV Sync Adjustment**: tune it per output if lips drift with a soundbar.
- Bluetooth headphones work through `Sound Out → Bluetooth`, but expect
  latency. Use `AV Sync` to compensate.

---

## 3. Privacy, ads and tracking (stock settings) 🟢

Menu names below are from webOS 5 EU firmware. If you can't find one, use the
search box under `All Settings`.

| Where | What to do |
|---|---|
| `General → About this TV → User Agreements` | **Untick everything optional**: Viewing Information (this is ACR), Voice Information, Interest-Based Advertising/Promotion, Privacy Policy extras. Keep only the mandatory Terms of Use (rejecting it disables the LG Content Store). |
| `General → Live Plus` (or `Additional Settings → Live Plus`) | **Off**. It's LG's ACR, which fingerprints what's on screen, including HDMI inputs. |
| `General → Additional Settings → Home Settings` | **Home Promotion: Off**, **Content Recommendation: Off**, **Home Auto Launch: Off** (stops the launcher bar popping up at power-on). |
| `General → Additional Settings → Advertisement` (if present) | Limit Ad Tracking: **On**, reset Advertising ID. |
| `General → Devices → TV Management / Mobile TV On` | **Turn On via Wi-Fi / Mobile TV On: Off**, unless you use phone casting or a ThinQ wake. |
| `General → Additional Settings → Quick Start+` | Your choice: On = fast power-on (the TV suspends instead of shutting down, with standby network activity); Off = cold boot, about 10 s. |
| Voice | Don't sign in to Alexa/Google Assistant if you don't use them. |
| LG Account | Optional. Apps work without it, and it's only needed for some store purchases. |

DNS blocking (Pi-hole / AdGuard Home / NextDNS) catches what's left. These
are commonly blocked domains that are safe to block:

```
ngfts.lge.com            # LG telemetry
eu.ad.lgsmartad.com      # EU ad server
eu.info.lgsmartad.com
eu.ibs.lgappstv.com      # info/ad backend (EU)
smartshare.lgtvsdp.com
lgtvonline.lge.com
```

Don't block `lgtvsdp.com` / `*.lgtvsdp.com` wholesale, `lgappstv.com`, or
`lge.com` wholesale. That breaks the store, the clock (SDP time), and app
logins. Check your DNS log for what this TV actually calls before adding more.

Root (§5) goes further and disables the ad/ACR apps themselves.

---

## 4. Rooting: status for this TV (Dec 2026) 🔴

| Method | Needs | Status on webOS 5 |
|---|---|---|
| [**SlopBro**](https://github.com/throwaway96/slopbro) (jsserver) | A PC with Python 3.8+ on the same LAN | **Works on webOS 4–9**, and only webOS 10/11 firmware from about Oct 2026 is fixed. **The route for `04.64.00` (§4.0).** A failed attempt does no harm. |
| [faultmanager-autoroot](https://github.com/throwaway96/faultmanager-autoroot) | Developer Mode + SSH | Latest webOS 5/6/7/9 firmware was **"essentially all patched" by 2025-08-24**. Works only if your firmware is old. |
| [dejavuln-autoroot](https://github.com/throwaway96/dejavuln-autoroot) | A USB stick | Recent webOS 5+ firmware is mostly patched. Works only on old firmware. |
| RootMyTV / crashd / WTA | — | Patched (2022 / Apr 2024 / recent). Ignore. |
| NVM (hardware) | Opening the TV | High-voltage, permanent-brick risk. Not recommended. |

Always check your exact model and firmware on
[CanI.RootMy.TV](https://cani.rootmy.tv/) first.

### 4.0 This TV: firmware `04.64.00` → use SlopBro

- `04.64.00` came out on **2026-05-13**. It's the newest webOS 5 build for
  the 2020 UN7x platform: LG's support page for the sister model
  43UN7300PDC lists it as the latest, after `04.63.25` from 2025-09-16.
- **faultmanager and DejaVuln are out.** By 2025-08-24 the latest webOS 5
  firmware was "essentially all patched", and this build is newer than that.
  Don't bother with Developer Mode + faultmanager, or the USB DejaVuln trick.
- **SlopBro should work.** LG's real jsserver fix shipped only to webOS 10/11
  firmware, around 2026-10-10. `04.64.00` came out five months before that,
  and SlopBro already works around LG's earlier, incomplete patch.
- SlopBro launches through one of these stock apps: `adoverlayex`,
  `adoverlay`, `acroverlay` or `tinybrowser`. **Don't mask or remove these
  before rooting.**
- **Pass `--webos-version 5` explicitly.** SlopBro's auto-detect reads the
  *firmware* major version (`04`), not the webOS version. That still picks
  usable apps here, but forcing 5 is cleaner.
- Not seen working on this exact model by anyone yet. A failed attempt is
  harmless. If it fails, the fallback is Developer Mode (§6).

### 4.1 Root with SlopBro

1. TV and PC on the same network. Note the TV's IP address
   (`Settings → General → Network → Wired/Wi-Fi → Advanced`). Give it a
   **DHCP reservation**.
2. `Settings → General → Devices → TV Management`: **LG Connect Apps** (or
   *Mobile TV On*) must be **on**, because SlopBro uses the SSAP pairing on
   port 3000/3001.
3. On the PC:
   ```sh
   git clone https://github.com/throwaway96/slopbro.git
   cd slopbro
   python3 slopbro.py --webos-version 5 <TV_IP>
   ```
4. **Accept the pairing prompt on the TV.** Status shows on screen. The script
   installs Homebrew Channel and enables persistence.
5. Troubleshooting: `--local-ip <PC_IP>` if the TV never connects back;
   `--test-server simple` to test TV-to-PC HTTP from the TV browser;
   `--curl-insecure` if the TV clock is wrong (e.g. after DNS-blocking SDP);
   `--debug` for logs.
6. Reboot the TV and check that **Homebrew Channel** is in the app list.

**Do not install LG's Developer Mode app on a rooted TV.** If it is
installed from §6, uninstall it **before** rebooting after a
faultmanager/dejavuln root.

### 4.2 Homebrew Channel settings (after root)

Open Homebrew Channel, then **Settings**:
- **SSH: On**. Then add your public key and stop using the default `alpine`
  password:
  ```sh
  ssh root@<TV_IP>   # first time: password "alpine"
  mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys   # paste your id_ed25519.pub, Ctrl-D
  ```
- **Telnet: Off** once SSH works. It's unauthenticated root on the LAN.
- **Startup scripts (init.d): On**.
- **Block system updates: On**, if your HBC version shows it. Leave
  **disable telemetry** on.
- **Failsafe mode** helps if a startup script crashes the boot: you get an
  emergency telnet shell. Remove `/var/luna/preferences/webosbrew_failsafe`
  once fixed.

### 4.3 Root rules

- Updating firmware on a rooted TV *may* keep root, but it isn't guaranteed,
  and a patched update rules out re-rooting. **Don't update.**
- Write only to `/media/developer`, `/var/lib/webosbrew`, `/tmp` and
  `/home/root`. Never write to the read-only rootfs (you can't anyway, and
  attempts to remount it are how TVs get bricked).
- To un-root: Homebrew Channel → *Remove* (or `Settings → General → Reset
  to Initial Settings`, which wipes the HBC data).

---

## 5. Root-level customization (this repo, adapted to webOS 5) 🔴

The code in this repo was built for webOS 9. On webOS 5, check each piece
before enabling it.

### 5.1 Ads / ACR apps ([`ads/`](../ads/))

The package names in `disable_ads.sh` are webOS 9's. **List your own first:**

```sh
ls /usr/palm/applications/ | grep -Ei 'ad|acr|livepick|demo|promo|recommend|dangbei'
luna-send -n 1 -f luna://com.webos.applicationManager/listApps '{}' | grep -E '"id"' | sort
```

Edit `TARGETS` so it lists only IDs that exist on your TV, then run it. The
bind-mount approach works the same on webOS 5. Undo with `undo_ads.sh`. Do
**not** mask anything you can't identify: masking system apps such as
`com.webos.app.home`, `livetv` or `inputcommon` breaks the UI.

### 5.2 Custom home launcher ([`custom_home/`](../custom_home/))

- The web app (`index.html`, `PalmServiceBridge` → `applicationManager/launch`)
  works on webOS 5, whose WAM is Chromium 68-based. **Avoid newer JS/CSS**
  (optional chaining `?.`, `??`, CSS `gap` on flexbox, `aspect-ratio`) or
  transpile. The current `index.html` uses ES5-style JS (fine) but uses
  **flexbox `gap`** in 5 rules (`.row`, `.tile-wrap`, the input tiles), which
  Chromium 68 ignores, so tiles will butt together. Replace each with child
  margins, e.g. `.row > * + * { margin-left: 22px; }`.
- Replace the app IDs and HDMI mapping with yours (see the root README).
  Common IDs on webOS 5: `youtube.leanback.v4`, `netflix`, `amazon`,
  `com.webos.app.hdmi1`…`hdmi4`, `com.webos.app.livetv`,
  `com.webos.app.browser`, `org.webosbrew.hbchannel`.
- Install it as an IPK, as the root README describes. The Dev Manager desktop
  app (§6) can also install an IPK you build on the PC with `ares-package`.

### 5.3 Watchers ([`watchers/`](../watchers/))

- **Check `python3` first:** `command -v python3`. Many webOS 5 images don't
  ship it. If it's missing, use the shell equivalent for the power-state
  watcher (untested on this model):
  ```sh
  #!/bin/sh
  # /media/developer/custom_home/powerstate_watcher.sh
  APP=com.naveen.customhome   # change to your launcher's id
  luna-send -i -f luna://com.webos.service.tvpower/power/getPowerState '{"subscribe":true}' |
  while read -r line; do
    case "$line" in *'"state": "Active"'*|*'"state":"Active"'*)
      [ "$last" = active ] || {
        luna-send -n 1 luna://com.webos.applicationManager/closeByAppId "{\"id\":\"$APP\"}" >/dev/null 2>&1
        luna-send -n 1 luna://com.webos.applicationManager/launch "{\"id\":\"$APP\"}" >/dev/null 2>&1
      }; last=active ;;
    *'"state"'*) last=other ;;
    esac
  done
  ```
- Home-key watcher: the input device and key code on this TV's remote
  (AKB75675304, IR, or MR20GA Magic Remote) will differ from the repo's
  `event1/773`. Capture them with the method in the root README. Without
  python3, use [**lginputhook**](https://github.com/Simon34545/lginputhook)
  from Homebrew Channel instead, which remaps any remote key to any app,
  including Home.
- With **Quick Start+ on**, the TV suspends instead of rebooting, so the
  power-state watcher is what gets triggered at power-on. init.d alone won't.

### 5.4 Other root extras (Homebrew Channel repository)

| App | What it does |
|---|---|
| **lginputhook** | Remap remote buttons (Netflix/Prime/Disney buttons → Jellyfin, Kodi, custom home) |
| **PicCap + Hyperion.NG** | Ambilight-style bias lighting from screen capture (needs an LED strip and an ESP32/WLED) |
| **Custom screensaver** | Replace the stock "Fireworks"/ad screensaver |
| **webOS Dev Manager (on-TV)** | File browser, logs, IPK install |
| **Kodi** | Full media centre (root needed for the best performance on webOS 5) |

---

## 6. No-root path: Developer Mode 🟡

If root fails or you don't want it:

1. Create an account at [webostv.developer.lge.com](https://webostv.developer.lge.com/).
2. Install **Developer Mode** from the LG Content Store, sign in, and set
   **Dev Mode Status: On**, then **Key Server: On**. The TV reboots.
3. Install [**webOS Dev Manager**](https://github.com/webosbrew/dev-manager-desktop)
   on the PC, add the TV with the passphrase shown in the Dev Mode app, and
   install IPKs.
4. The Dev Mode session **expires** (the counter starts at about 1000 h
   and needs renewing). Dev Manager can generate a **scheduled renewal script**
   (needs `curl`, `jq` and `ssh` on an always-on box such as a NAS or router).
   Apps you sideloaded **disappear** if the session expires.
5. The Homebrew Channel IPK also installs in Dev Mode as an app store, but
   without root features (no init.d, no SSH as root, no ad masking).

---

## 7. Apps 🟢/🟡

| Need | App | Source |
|---|---|---|
| Ad-free YouTube | [**YouTube AdFree** (youtube-webos)](https://github.com/webosbrew/youtube-webos): ad blocking, SponsorBlock, no Shorts, forced max quality, audio-only (blue button). **Uninstall the official YouTube app first.** Green button = settings. | Homebrew Channel or Dev Manager IPK |
| Own media server | **Jellyfin** (official app in the LG Content Store; the newer build is in the HBC repo) | Store / HBC |
| | **Plex** | Store |
| Everything else | **Kodi** | HBC |
| PC game streaming | **Moonlight** (from Sunshine/Apollo on the PC). Use 4K60 on wired Ethernet, which on this TV is 100 Mbit. Use 1080p60 on 2.4 GHz Wi-Fi. | HBC |
| Browser | Stock browser is fine for occasional use | Built in |

Note: the Ethernet port is **100 Mbit/s**, which is enough for 4K HDR remux
up to about 80 Mbit/s. 5 GHz Wi-Fi is often faster than that in practice.

---

## 8. Home screen and launcher (stock) 🟢

- **Edit the launcher bar:** press Home, then long-press OK on an app (or
  scroll right to the **pencil/Edit** tile). Move, delete and reorder apps,
  putting the most-used first. Remove apps you never use (LG Channels,
  Sports, Shopping, etc.). Apps that can't be uninstalled can still be
  pushed to the end.
- **Input Hub:** rename inputs and set icons (Game Console, PC, Blu-ray). The
  icon also changes the processing, e.g. PC → 4:4:4.
- **Turn off the start-up app:** `General → Additional Settings → Home
  Settings → Home Auto Launch: Off`. To boot straight to the last input, use
  `General → Additional Settings → Start-up Input` / "Last used input".
- **Screensaver / no-signal screen:** `General → Additional Settings →
  Screen Saver Promotion: Off` if present (removes sponsored screensaver content).
- For a launcher that fully replaces the stock home, root and use §5.2.

---

## 9. Remote tips 🟢

- The stock remote is the **AKB75675304** (IR). It's compatible with the
  **Magic Remote MR20GA** (pointer, scroll wheel, voice, NFC Tag On). The
  MR21GA/MR22GA/MR23GA usually pair too. Pair by pointing at the TV and
  holding the **Wheel/OK** button for 5 s. Re-pair: hold **Home + Back**
  for 5 s, then repeat.
- **Number-key shortcuts:** long-press a number key (1–8) to assign the
  current app or input to it, then long-press to launch it. Long-press **0**
  to edit them.
- **Quick Settings:** the **gear** button (or long-press). The `All
  Settings` shortcut and the Picture/Sound mode toggles are there.
- **Mute** long-press: Accessibility menu.
- **Phone as remote:** the **LG ThinQ** app (needs an LG account) or
  `lgtv`/`bscpylgtv` CLIs for scripting (SSAP on 3000/3001).
- **HDMI-CEC (Simplink):** turn it on so the soundbar, console or Apple TV
  power and volume follow the TV remote. Turn it off if devices wake the TV
  at random.
- After root: remap the Netflix/Prime buttons with **lginputhook** (§5.3).

---

## 10. Maintenance

- Back up the custom files: `tar czf /tmp/custom.tgz /media/developer/custom_home
  /var/lib/webosbrew/init.d` and `scp` it off the TV.
- Homebrew Channel → update apps from time to time (YouTube AdFree breaks
  when Google changes things).
- If something goes badly wrong: Failsafe telnet (§4.2) → remove the bad
  init.d script → reboot. Last resort: `Reset to Initial Settings` (keeps
  firmware, wipes root + apps).
- Re-check [CanI.RootMy.TV](https://cani.rootmy.tv/) **before** ever
  accepting a firmware update.

---

## Sources

- SlopBro status: <https://github.com/throwaway96/slopbro>
- faultmanager patch status (2025-08-24): <https://github.com/throwaway96/faultmanager-autoroot>
- DejaVuln patch status: <https://github.com/throwaway96/dejavuln-autoroot>
- Method overview: <https://webosbrew.org/rooting> · <https://cani.rootmy.tv/>
- Homebrew Channel: <https://github.com/webosbrew/webos-homebrew-channel>
- YouTube AdFree: <https://github.com/webosbrew/youtube-webos>
- Dev Manager: <https://github.com/webosbrew/dev-manager-desktop>
- Picture baseline: RTINGS LG UN7300 (sister model) settings page <https://www.rtings.com/tv/reviews/lg/un7300/settings>

**Unverified on this exact unit** (check against your menus): menu paths
vary by firmware; the DNS list; webOS 5 ad package names; whether python3
is present; the HBC "Block system updates" option; Magic Remote models
other than the MR20GA.
