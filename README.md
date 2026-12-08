![Logo](https://gmrs-link.com/images/node_track/Node-tracking.png)

![Release Version](https://img.shields.io/badge/Version-v8.0.6-blue?color=blue)
![OS Version](https://img.shields.io/badge/OS-Linux_*_Hamvoip-red?color=red)
![OS Version](https://img.shields.io/badge/OS-Linux_*_ASL3-purple?color=purple)

# GMRS-Link - GPS Node Tracking

GPS tracking for GMRS nodes. Your node reads its position from a USB GPS receiver and sends it to the GMRS-Link live map.

## Before you start

You will need:

* A GMRS node running **HamVoIP** or **ASL3** that you can SSH into
* A **VFAN USB GPS receiver** ([Amazon link](https://www.amazon.com/dp/B073P3Y48Q/))
* A **GMRS Node Tracking account**: [request one here](https://gmrs-link.com/gnt/signup.php). You choose your password when you sign up, and you'll get an e-mail once your account is approved.

---

## Step 1: Install

1. SSH into your node and open a bash shell.
2. Copy and paste this line, then press **ENTER**:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Justice57201/GPS_Node/main/gps_installer.sh)"
```

3. The installer detects whether your node runs **HamVoIP** or **ASL3**. Press **ENTER** to confirm, or type `n` to pick the other one.
4. When asked, enter your **node number**. If the installer found it already, just press **ENTER**.
5. The install finishes on its own. Move on to Step 2.

> [!NOTE]
> **Where the files go:**
> * HamVoIP: `/root/GPS`
> * ASL3: `/opt/GPS`
>
> On ASL3, use `/opt/GPS` everywhere this guide says `/root/GPS`.

---

## Step 2: Plug in the GPS receiver

Plug the VFAN GPS receiver into a USB port on your node, then run:

```bash
dmesg | grep tty
```

You should see something like this:

```text
[0.000859] printk: console [tty1] enabled
[5.950629] 3f201000.serial: ttyAMA0 at MMIO 0x3f201000 (irq = 81, base_baud = 0) is a PL011 rev2
[8.403356] cdc_acm 1-1.2:1.0: ttyACM0: USB ACM device
```

Look for the line with **USB ACM device**. It will almost always say `ttyACM0` or `ttyACM1`.

* `ttyACM0` is the default, so there's nothing to change.
* If it says `ttyACM1`, remember it for Step 3.

---

## Step 3: Edit the config file

Open the sender file:

```bash
nano /root/GPS/gps_sender.py      # HamVoIP
```

```bash
nano /opt/GPS/gps_sender.py       # ASL3
```

Near the top is the **USER CONFIG** section. It looks like this. The values below are an example, so change them to match your node:

```python
#-----------------------------------------#
#               USER CONFIG               #
#-----------------------------------------#

CALLSIGN = 'WRXX123'          # Your callsign only -- no dash or number
SSID = 1                      # 1 = callsign alone (WLMR400)
                              # 2 and up = extra units (WLMR400-2, WLMR400-3 ...)
ICON = 'pin_blue'             # See pin list
DEBUG = False                 # Debug output
INCLUDE_SPEED = False         # True / False
INCLUDE_TRAIL = False         # True / False

OVERRIDE_ALWAYS_RUN = False   # True = ignore flag file and always run

# ---- Fixed Base Station (no GPS receiver needed) ---- #
# For a base that never moves: type in its location and it checks in on its own
# schedule (every hour, set by the server) instead of reading a GPS.

FIXED_POSITION = False        # True = fixed base station, False = use the GPS receiver
FIXED_LAT = 0.0               # Latitude in decimal degrees, e.g. 32.77665 (north is +)
FIXED_LON = 0.0               # Longitude in decimal degrees, e.g. -96.79699 (west is -, so US is minus)

# ---- Map extras (all optional) ---- #

INCLUDE_HEADING = True        # Direction arrow on the map while moving
INCLUDE_GPS_INFO = True       # Altitude + satellite count in the popup
NODE_TYPE = 'mobile'          # 'mobile', 'base', 'repeater', 'portable' or '' for none
NETWORK = ''                  # Network name, e.g. 'T.G.L.N', 'G.F.N', 'N.E.G', '' for none (20 max limit)
NODE_LINK = ''                # Status page URL, e.g. 'https://...' -- '' for none

# ---- Profile Card (all optional) ---- #
# Shown when someone clicks your callsign on the map. '' for none.

NAME = ''                     # Your name, e.g. 'John' (30 max)
LOCATION = ''                 # e.g. 'Dallas, TX' (40 max)
BIO = ''                      # A sentence or two about you (200 max)
FREQ = ''                     # Frequency people listen on (simplex, or the repeater output), e.g. '462.650'
TONE = ''                     # Tone on FREQ, e.g. '141.3' or 'D023' -- '' for none
TX_FREQ = ''                  # Repeater only: the input people transmit on, e.g. '467.650' -- '' for simplex
TX_TONE = ''                  # Repeater only: tone to transmit with -- '' = same as TONE

# ---- Credentials From Registration ---- #

AUTH_USER = "YOUR_USERNAME"   # Username
AUTH_PASS = "YOUR_PASSWORD"   # Password

# --------------------------------------- #
# ----  Do Not Touch Below this Line  --- #
# --------------------------------------- #
```

> [!IMPORTANT]
> * Keep the quote marks around text values like `'WRXX123'`.
> * `True` and `False` start with a capital letter and have **no** quotes.
> * Don't change anything below the **Do Not Touch Below this Line** line.

### Basic settings

| Setting | What to put there |
|---|---|
| `CALLSIGN` | Your call sign **only**, e.g. `'WRXX123'`. No dash and no number. |
| `SSID` | Which unit this is. `1` shows your call sign alone (`WRXX123`). `2` to `10` are for extra units and show as `WRXX123-2` up to `WRXX123-10`. |
| `ICON` | The pin shown on the map. Pick one from the [Map Icons](https://gmrs-link.com/map/icons/map_icons.pdf) list, e.g. `'pin_blue'` or `'pickup'`. |
| `DEBUG` | `True` prints extra output for testing the connection. Use `False` for normal use. |
| `INCLUDE_SPEED` | `True` for mobile nodes, `False` for base stations. |
| `INCLUDE_TRAIL` | `True` leaves a trail on the map showing where you've been. `False` for no trail. |
| `OVERRIDE_ALWAYS_RUN` | `False` lets you turn tracking on and off from your radio (see [How to use](#how-to-use)). `True` ignores the on/off flag file and always runs. |

> [!NOTE]
> **How often your node reports is automatic.** Every 15 seconds when driving slowly, 20 seconds in town,
> 15 seconds on the highway and every 5 minutes when parked, plus right away when you start moving, stop or turn.
> A fixed base station checks in once an hour.
> The GMRS-Link server sets these rates, so there's nothing to change on your node.

### Fixed base station (no GPS receiver)

If this node never moves, it doesn't need a GPS receiver. Set:

| Setting | What to put there |
|---|---|
| `FIXED_POSITION` | `True` |
| `FIXED_LAT` | Your latitude in decimal degrees, e.g. `32.77665` |
| `FIXED_LON` | Your longitude in decimal degrees, e.g. `-96.79699`. **US longitudes are negative.** |

To find your coordinates, use the [Find your coordinates](https://gmrs-link.com/gnt/location.html) page:
put the pin on your base station and copy the three lines it gives you. Or right-click your location in
Google Maps -- the first line of the menu is `latitude, longitude`.

The node then checks in once an hour instead of every few minutes, and shows on the map as a
fixed base station. You can skip Step 2 (the GPS receiver). Turning tracking on and off with
`*A50` / `*A51` works the same.

> [!NOTE]
> Your base station's location is shown publicly on the map. If you'd rather not show your exact
> address, round the numbers to 3 decimal places (about 100 m), e.g. `32.777` and `-96.797`.

### Map extras (optional)

These add more detail to your pin on the map. Leave them as they are if you're not sure.

| Setting | What it does |
|---|---|
| `INCLUDE_HEADING` | `True` shows a direction arrow on your pin while you're moving. |
| `INCLUDE_GPS_INFO` | `True` adds altitude and satellite count to the popup when someone clicks your pin. |
| `NODE_TYPE` | `'mobile'`, `'base'`, `'repeater'` or `'portable'`. Use `''` for none. |
| `NETWORK` | The network your node is on, e.g. `'T.G.L.N'`, `'G.F.N'` or `'N.E.G'`. Up to 20 characters. Use `''` for none. |
| `NODE_LINK` | A link to your node's status page, starting with `https://`. Use `''` for none. |

### Profile card (optional)

When someone clicks your callsign on the map, a card opens with your name, location, bio, and the
frequency and tone each of your units is on. Leave any of these as `''` to skip it.

| Setting | What to put there |
|---|---|
| `NAME` | Your name, e.g. `'John'`. Up to 30 characters. |
| `LOCATION` | Where you are, e.g. `'Dallas, TX'`. Up to 40 characters. |
| `BIO` | A sentence or two about yourself. Up to 200 characters. |
| `FREQ` | The frequency people listen on, in MHz, e.g. `'462.650'`. For simplex that's just your frequency; for a repeater it's the output. |
| `TONE` | The tone on `FREQ`: a CTCSS tone like `'141.3'` or a DCS code like `'D023'`. |
| `TX_FREQ` | Repeaters only: the input people transmit on, e.g. `'467.650'`. Leave `''` for simplex. |
| `TX_TONE` | Repeaters only: the tone to transmit with. Leave `''` if it's the same as `TONE`. |

> [!NOTE]
> * Everything here is shown publicly on the map, so only put in what you're happy to share.
> * If your text has an apostrophe in it, use double quotes around it: `BIO = "I'm mobile most days"`.
> * With more than one unit, `NAME`, `LOCATION` and `BIO` only need to be set on one of them.
>   `FREQ`, `TONE`, `TX_FREQ` and `TX_TONE` are set on each unit.
> * With `TX_FREQ` set, the card shows the repeater pair: **RX** (listen) and **TX** (talk), each with its tone.
> * After changing these, restart the service (Step 4).

### Login

| Setting | What to put there |
|---|---|
| `AUTH_USER` | Your **call sign**. It's your username. |
| `AUTH_PASS` | The **password you chose** when you signed up, typed exactly. Forgot it? [Reset it here](https://gmrs-link.com/gnt/reset.php). |

> [!TIP]
> **More than one unit?** Use the same `CALLSIGN`, `AUTH_USER` and `AUTH_PASS` on each one, and give each unit its own `SSID`.
> * Base station: `SSID = 1` shows as `WRXX123`
> * Truck: `SSID = 2` shows as `WRXX123-2`
> * Portable: `SSID = 3` shows as `WRXX123-3`

### GPS device

If Step 2 showed `ttyACM1`, find this line in the same file and change `ttyACM0` to `ttyACM1`:

```python
DEVICE = '/dev/ttyACM0'
```

When you're done, save and close the file. In nano, press **Ctrl+O**, then **ENTER**, then **Ctrl+X**.

---

## Step 4: Restart the service

```bash
systemctl restart gps_sender.service
```

Run this again any time you change `gps_sender.py`.

---

## How to use

Use your radio's DTMF keypad or Supermon:

| Command | Action |
|---|---|
| `*A50` | Enable GPS tracking |
| `*A51` | Disable GPS tracking |
| `*A52` | Update to the latest version (see [Updating](#updating)) |

Then open the [live map](https://gmrs-link.com/map/) and check that your pin shows up.

> [!NOTE]
> * Every time you reboot the node, you need to re-enable GPS tracking with `*A50`, unless `OVERRIDE_ALWAYS_RUN = True`.
> * Any time you change `gps_sender.py`, run `systemctl restart gps_sender.service`.

---

## Updating

When a new version comes out, run:

```bash
/root/GPS/gps_update.sh      # HamVoIP
```

```bash
/opt/GPS/gps_update.sh       # ASL3
```

or send `*A52` from your radio. From the radio you'll hear when the update starts, and whether it
finished, failed, or found nothing new.

The updater:

* checks GitHub and stops if you already have the latest version
* keeps your settings (call sign, SSID, icon, login, GPS device and the rest)
* backs up the old version to the `backup` folder inside the GPS folder
* restarts the service, and puts the old version back on its own if the new one doesn't start

Watch the result with `journalctl -t GPS -f`. That's also where `*A52` reports what happened.

> [!NOTE]
> If a new version adds a setting, it starts with its default value and the updater lists it in the log.
> Open `gps_sender.py` afterwards if you want to change it.

---

## Viewing the logs

If your pin isn't showing up, the log will usually tell you why.

| What | Command |
|---|---|
| Watch the sender live | `journalctl -u gps_sender -f` |
| Last 50 lines | `journalctl -u gps_sender -n 50` |
| DTMF enable / disable, updates | `journalctl -t GPS -f` |

Press **Ctrl+C** to stop watching. For more detail, set `DEBUG = True` in `gps_sender.py`, restart the service, and watch the log again. Set it back to `False` when you're done.

> [!NOTE]
> HamVoIP clears the log every time the node reboots. To keep it, run:
> ```bash
> mkdir -p /var/log/journal && systemctl restart systemd-journald
> ```

### Common log messages

| Message | What it means |
|---|---|
| `GPS Sender Ver 8.0.6 starting for WRXX123` | Started normally. The name at the end is how you'll show on the map. |
| `Profile card: BIO, FREQ, NAME` | Shown at start. Lists the profile card settings you filled in. |
| `Fixed base station at ... -- checking in every 60 min` | Running as a fixed base station. No GPS receiver is needed. |
| `GPS disabled (waiting for flag file)` | Tracking is off. Send `*A50` to turn it on. |
| `GPS enabled` followed by nothing | No GPS fix yet. Normal for the first few minutes, or if the GPS can't see the sky. |
| `Error opening serial port` | The GPS isn't on `/dev/ttyACM0`. Re-check Step 2 and the `DEVICE` line. (Base station without a GPS? Set `FIXED_POSITION = True`.) |
| `CONFIG ERROR in gps_sender.py` | A setting is wrong or still has its placeholder (`YOUR_CALLSIGN`, `YOUR_USERNAME`, `YOUR_PASSWORD`). The rest of the line says which one. |
| `Server rejected authentication` | `AUTH_USER` isn't your call sign, or `AUTH_PASS` isn't your password. Forgot it? [Reset it here](https://gmrs-link.com/gnt/reset.php). |
| `username must match the callsign` | Your login can only send for its own call sign. Check `CALLSIGN` and `AUTH_USER`. |
| `not allowed -- use CALLSIGN alone or CALLSIGN-2 to CALLSIGN-10` | `SSID` is out of range. Use `1` to `10`. |
| `Icon '...' not found on the server` | That icon name isn't on the map. Check the spelling against the Map Icons list. |
| `Network name is ... characters` | `NETWORK` is too long. Keep it to 20 characters. |
| `Bio is ... characters -- limit is 200 (shortened)` | Your bio was cut off on the map. Shorten `BIO` (same for `NAME` and `LOCATION`). |
| `Frequency ... is outside` | `FREQ` or `TX_FREQ` isn't a GMRS frequency. Use MHz, e.g. `'462.650'`. |
| `Tone ... not understood` | `TONE` should look like `'141.3'` or `'D023'`. |
| `update: Already up to date` | The updater found nothing new. |
| `update: Updated to Ver ...` | The update worked. Any new settings are listed on the next line. |
| `update: FAILED: ...` | The update didn't happen, or the old version was put back. The rest of the line says why. |

---

## Troubleshooting

| Problem | Try this |
|---|---|
| Not showing on the map | Watch the log (see [Viewing the logs](#viewing-the-logs)) and check the message against the table above. Make sure `AUTH_USER` is your call sign and `AUTH_PASS` is your password, typed exactly. |
| Script won't start after editing | Usually a missing quote mark or a lowercase `true` / `false`. Compare with the example above. The log shows `CONFIG ERROR` if a setting is wrong. |
| No `ttyACM` device in Step 2 | Unplug the GPS, wait a few seconds, and plug it back in. Try another USB port. |
| No position or no fix | The GPS needs a view of the sky. Move it near a window or outside. The first fix can take several minutes. |
| Default pin instead of your icon | Check the `ICON` spelling against the Map Icons list. |
| Two units keep replacing each other on the map | Each unit needs a different `SSID`. |
| Wrong name on the map | `CALLSIGN` is your call sign only. Set the `-2`, `-3` ending with `SSID`, not in `CALLSIGN`. |
| Card doesn't change after editing the profile | Restart the service (Step 4). The profile is only sent at start, when GPS is turned on, and once a day. |
| Update says "newer than GitHub" | Your node has a test version with a higher number. Run the updater with `--force` once. |

---

## Uninstall

```bash
/root/GPS/gps_uninstall.sh      # HamVoIP
```

```bash
/opt/GPS/gps_uninstall.sh       # ASL3
```

Type **y** and press **ENTER** when asked to confirm.

---

## Author

* [WRQC343](https://www.gmrs-link.com)
