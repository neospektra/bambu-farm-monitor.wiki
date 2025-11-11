# First-Time Setup

Complete walkthrough of the setup wizard for new installations.

## Overview

When you first access Bambu Farm Monitor, the setup wizard automatically launches to help you configure your printers. This guide walks through each step in detail.

## Accessing the Setup Wizard

### Automatic Launch

The wizard launches automatically when:
- No printers are configured
- You access the application for the first time
- Configuration file is missing or empty

### Manual Launch

If you need to re-run the wizard:
1. Delete the configuration file
2. Restart the container
3. Access the web UI

```bash
docker exec bambu-farm-monitor rm /app/config/printers.json
docker restart bambu-farm-monitor
```

## Setup Wizard Steps

### Step 1: Welcome Screen

**What You'll See:**
- Welcome message
- Brief overview of features
- Option to import existing configuration

**Actions:**
- Click **"Start Setup"** to begin
- Or click **"Import Configuration"** if you have a backup

### Step 2: Number of Printers

**What You'll See:**
- Dropdown to select number of printers (1-10+)

**Choose:**
- Select how many printers you want to monitor initially
- You can add more later in Settings

**Recommendation:**
- Start with your primary printers
- Add others after verifying the first ones work

### Step 3: Printer Details

For each printer, you'll enter four pieces of information:

#### Printer Name

**What to Enter:**
- Any friendly name you choose
- Examples:
  - "Farm P1S #1"
  - "Shop X1 Carbon"
  - "Basement Printer"
  - "Office A1 Mini"

**Tips:**
- Use descriptive names if you have multiple
- Include location or purpose
- Keep it short (displays in small spaces)

#### IP Address

**What to Enter:**
- Local network IP address
- Format: `192.168.1.100`

**How to Find:**

**Method 1: Printer Display (Easiest)**
```
Printer → Settings → Network → Connection Info
```

**Method 2: Router**
- Check DHCP client list
- Look for "Bambu" devices

**Method 3: Network Scanner**
- Use Fing app (iOS/Android)
- Or `nmap -sn 192.168.1.0/24` (Linux/Mac)

**Common Mistakes:**
- ❌ Using hostname instead of IP
- ❌ Wrong subnet (192.168.0.x vs 192.168.1.x)
- ❌ Typos in numbers

See [Finding Printer Information](Finding-Printer-Information.md) for detailed instructions.

#### Access Code

**What to Enter:**
- 8-digit MQTT password
- Example: `12345678`

**How to Find:**
```
Printer → Settings → Network → MQTT → Access Code
```

**Important Notes:**
- ⚠️ MQTT must be enabled
- ⚠️ Case sensitive (though it's only numbers)
- ⚠️ Exactly 8 digits
- ⚠️ Write it down - you won't see it again

**If You Lost It:**
1. Disable MQTT on printer
2. Re-enable MQTT
3. New code will be generated
4. Update in Bambu Farm Monitor

#### Serial Number (Recommended)

**What to Enter:**
- Printer serial number
- Format: `01P00A411800001`

**How to Find:**
```
Printer → Settings → Device → Serial Number
```

**Is This Required?**
- Not strictly required
- Highly recommended for reliable status updates
- Without it, status may not display correctly

**Common Mistakes:**
- ❌ Confusing with model number
- ❌ Including spaces or dashes
- ❌ Wrong case (use uppercase)

### Step 4: Review Configuration

**What You'll See:**
- Summary of all printers
- Name, IP, access code preview, serial number
- Edit and delete buttons

**Actions:**
- Review each printer
- Click **"Edit"** to modify any details
- Click **"Delete"** to remove a printer
- Click **"Add Another"** to add more printers

**Verification Checklist:**
- ✅ Printer names are descriptive
- ✅ IP addresses are correct
- ✅ Access codes are 8 digits
- ✅ Serial numbers match printer

### Step 5: Complete Setup

**What Happens:**
1. Configuration is saved to `/app/config/printers.json`
2. go2rtc streams are initialized
3. MQTT connections are established
4. You're redirected to the dashboard

**Initial Connection:**
- May take 10-15 seconds
- Video streams load first
- Status updates follow

## What to Expect After Setup

### Immediate (0-5 seconds)

**Dashboard Loads:**
- Printer cards appear
- Layout is set to "Auto" by default
- Loading indicators for video and status

### Within 15 seconds

**Video Streams:**
- Live camera feeds appear
- May show loading briefly
- Black screen if connection fails

**Status Updates:**
- Print progress (if currently printing)
- Temperatures (nozzle and bed)
- Connection status indicator

### Within 30 seconds

**AMS Information (if equipped):**
- Filament colors display
- Active tray indicator
- Humidity percentage

## Verification Steps

### 1. Check Video Streams

**Expected:**
- ✅ Live camera feed from each printer
- ✅ Smooth video without lag
- ✅ Clear image quality

**If Problems:**
- Black screen → Wrong IP or access code
- Loading forever → Network/firewall issue
- Laggy video → Bandwidth or WiFi signal

See [Video Stream Issues](Video-Stream-Issues.md) for troubleshooting.

### 2. Check Status Updates

**Expected:**
- ✅ "Connected" status indicator (green dot)
- ✅ Current temperatures displayed
- ✅ Print progress if currently printing
- ✅ AMS colors if equipped

**If Problems:**
- "Disconnected" → MQTT connection failed
- "Loading status..." → Wrong serial number or MQTT disabled
- No AMS colors → Check printer has AMS, update to v3.3.3+

See [MQTT Connection Problems](MQTT-Connection-Problems.md) for troubleshooting.

### 3. Test Layout Controls

**Try:**
- Click different layout buttons (1x1, 2x2, 2x1, 3x1, 4x1)
- Layouts should change immediately
- Selection is highlighted in green

**If Problems:**
- Layouts don't change → Hard refresh (Ctrl+Shift+R)
- Buttons not visible → Browser compatibility issue

### 4. Test Resizing

**Try:**
- Drag resize handle (↘) on bottom-right of printer card
- Window should resize smoothly
- Other windows adjust automatically

### 5. Test Fullscreen

**Try:**
- Click fullscreen button (⛶) on video
- Should enter fullscreen mode
- Press Esc to exit

## Post-Setup Recommendations

### 1. Create a Backup

**Immediately after successful setup:**
1. Click Settings icon (⚙️)
2. Click "Export Configuration"
3. Save JSON file to safe location

**Why:**
- Easy recovery if configuration is lost
- Migrate to new server
- Share configuration across instances

See [Backup and Restore](Backup-and-Restore.md) for details.

### 2. Set Static IPs for Printers

**Recommended to prevent IP changes:**
1. Log into your router
2. Find DHCP Reservations or Static IP settings
3. Reserve current IPs for printer MAC addresses

**Why:**
- Prevents connection loss if IP changes
- No need to reconfigure after router reboot
- More reliable long-term

### 3. Bookmark the Dashboard

**Add to browser bookmarks:**
```
http://YOUR_SERVER_IP:8080
```

**For mobile devices:**
- iOS: Add to Home Screen
- Android: Add to Home Screen

### 4. Test Connection from Other Devices

**Try accessing from:**
- Other computers on network
- Mobile phones/tablets
- Different rooms to test WiFi coverage

### 5. Customize Your Layout

**Choose a layout that fits your needs:**
- **Auto**: Responsive, adapts to screen size
- **1x1**: Single large view, focus on one printer
- **2x2**: Four printers in grid
- **2x1**: Two printers side-by-side
- **3x1**: Three columns
- **4x1**: Four columns

See [Layout Customization](Layout-Customization.md) for details.

## Common Setup Issues

### Issue: Setup Wizard Doesn't Appear

**Symptoms:**
- Dashboard shows "No printers configured"
- No wizard pops up

**Solutions:**
1. Clear browser cache
2. Hard refresh (Ctrl+Shift+R)
3. Navigate directly to `/setup.html`
4. Check browser console for errors

### Issue: Cannot Save Configuration

**Symptoms:**
- "Complete Setup" button does nothing
- Error message appears

**Solutions:**
1. Check all fields are filled
2. Verify access codes are 8 digits
3. Check browser console for errors
4. Verify volume is writable:
   ```bash
   docker exec bambu-farm-monitor ls -la /app/config
   ```

### Issue: Video Streams Don't Load

**Symptoms:**
- Black screens after setup
- Loading indicators forever

**Solutions:**
1. Verify printer IPs are correct (ping them)
2. Check access codes (exactly 8 digits)
3. Ensure printers are powered on
4. Check firewall isn't blocking ports
5. Wait 30 seconds for initial connection

See [Video Stream Issues](Video-Stream-Issues.md) for detailed troubleshooting.

### Issue: Status Shows "Loading status..."

**Symptoms:**
- Video works but status doesn't update
- Shows "Loading status..." indefinitely

**Solutions:**
1. Verify serial numbers are correct
2. Check MQTT is enabled on printers
3. Test MQTT connection in Settings
4. Check printer firmware is up to date

See [MQTT Connection Problems](MQTT-Connection-Problems.md) for detailed troubleshooting.

### Issue: Some Printers Work, Others Don't

**Symptoms:**
- Mixed success
- Some video streams work, others don't

**Solutions:**
1. Check each printer individually:
   - Ping the IP
   - Verify access code
   - Check MQTT status
2. Common cause: Copy-paste errors in configuration
3. Use "Test MQTT Connection" for each printer

## Re-Running Setup

### When to Re-Run

**Good reasons:**
- Want to start over with clean configuration
- Made mistakes during initial setup
- Testing different configurations

**Bad reasons:**
- Minor changes (use Settings instead)
- Adding one printer (use Add Printer button)

### How to Re-Run

**Method 1: Delete and Restart**
```bash
docker exec bambu-farm-monitor rm /app/config/printers.json
docker restart bambu-farm-monitor
```

**Method 2: Import Existing Configuration**
1. Settings → Export Configuration
2. Edit JSON file
3. Setup → Import Configuration

**Method 3: Full Reset**
```bash
docker stop bambu-farm-monitor
docker rm bambu-farm-monitor
docker volume rm bambu-config
# Then reinstall
```

## Importing Existing Configuration

### From JSON File

**If you have a backup:**
1. Setup wizard → "Import Configuration"
2. Select JSON file
3. Review printers
4. Click "Complete Setup"

**JSON Format:**
```json
{
  "printers": [
    {
      "name": "Farm P1S #1",
      "ip": "192.168.1.100",
      "access_code": "12345678",
      "serial_number": "01P00A411800001"
    }
  ]
}
```

### From Another Instance

**To clone configuration:**
1. Export from original instance
2. Copy JSON file to new server
3. Import during setup on new instance

## Next Steps

After successful setup:

1. **[Layout Customization](Layout-Customization.md)** - Arrange your dashboard
2. **[Printer Configuration](Printer-Configuration.md)** - Add/edit printers
3. **[Backup and Restore](Backup-and-Restore.md)** - Protect your configuration
4. **[Common Issues](Common-Issues.md)** - Troubleshoot problems

## Support

If you encounter issues during setup:
- Check [Common Issues](Common-Issues.md)
- Search [GitHub Discussions](https://github.com/neospektra/bambu-farm-monitor/discussions)
- Ask for help in [Support](Support.md)
mdell@Beast21:~/bambu-qnap-viewer/docs/wiki$ cat Finding-Printer-Information.md
# Finding Printer Information

To configure Bambu Farm Monitor, you need three pieces of information for each printer:

1. **IP Address** - The local network address of the printer
2. **Access Code** - 8-digit MQTT password
3. **Serial Number** - Unique printer identifier (recommended)

This guide shows you how to find each of these.

## Finding the IP Address

There are several methods to find your printer's IP address.

### Method 1: Printer Display (Easiest)

1. On your printer's touchscreen, tap **Settings** (gear icon)
2. Navigate to **Network** → **Connection Info** or **LAN Settings**
3. The IP address is displayed (e.g., `192.168.1.100`)

**Note:** The exact menu location varies by printer model:
- **P1S/P1P**: Settings → Network → Wi-Fi → Details
- **X1 Carbon**: Settings → LAN Settings → IP Address
- **A1**: Settings → Device → Network Info

### Method 2: Bambu Studio

1. Open **Bambu Studio**
2. Go to **Devices** tab
3. Find your printer in the list
4. Right-click → **View Device Info** or hover over the printer name
5. The IP address is shown in the device details

### Method 3: Bambu Handy App

1. Open the **Bambu Handy** mobile app
2. Select your printer
3. Tap the **Settings** icon (⚙️)
4. Navigate to **Network Settings** or **Device Info**
5. The IP address is displayed

### Method 4: Router DHCP List

1. Log into your router's admin panel (typically `192.168.1.1` or `192.168.0.1`)
2. Find **DHCP Client List**, **Connected Devices**, or **LAN Status**
3. Look for devices named "Bambu" or with manufacturer "Bambu Lab"
4. Note the IP address

**Tip:** Device names usually include the printer model (e.g., "BambuLab-P1S-1234")

### Method 5: Network Scanner

Use a network scanning tool:

**Windows:**
```powershell
arp -a
```
Look for devices in your subnet

**Linux/Mac:**
```bash
nmap -sn 192.168.1.0/24
# Or use arp
arp -a
```

**Mobile Apps:**
- iOS: Fing, Network Analyzer
- Android: Fing, Network Scanner

### Assign Static IP (Recommended)

To prevent the IP from changing:

1. Log into your router
2. Find **DHCP Reservation** or **Static IP Assignment**
3. Reserve the current IP for your printer's MAC address
4. Save settings and reboot printer (optional)

This ensures the printer always gets the same IP address.

## Finding the Access Code

The access code is an 8-digit number used for MQTT authentication.

### Method 1: Printer Display (Primary Method)

1. Tap **Settings** on the printer touchscreen
2. Navigate to **Network** → **MQTT** or **LAN Access**
3. You'll see **Access Code** or **MQTT Password**
4. Note the 8-digit code (e.g., `12345678`)

**If MQTT is disabled:**
1. Toggle **MQTT** or **LAN Access** to **ON**
2. The access code will be displayed
3. Write it down - you won't see it again without resetting

**Important Notes:**
- The access code is generated when MQTT is first enabled
- If you lose it, you must disable and re-enable MQTT to generate a new one
- Each printer has its own unique access code

### Method 2: Bambu Studio

1. Open **Bambu Studio**
2. Go to **Devices**
3. Right-click your printer → **Edit Device**
4. The access code may be shown in the authentication section

**Note:** This only works if you previously saved the code in Bambu Studio

### Method 3: Reset Access Code

If you've lost the access code:

1. On the printer, go to **Settings** → **Network** → **MQTT**
2. Toggle MQTT **OFF**
3. Toggle MQTT **ON** again
4. A new access code will be generated
5. **Write it down immediately**

**Warning:** Changing the access code will break any existing MQTT connections (including Bambu Studio if configured for LAN mode).

## Finding the Serial Number

The serial number uniquely identifies your printer and is used for MQTT topic routing.

### Method 1: Printer Display

1. Tap **Settings** on the touchscreen
2. Navigate to **Device** or **About**
3. Look for **Serial Number** or **SN**
4. Format: Usually starts with `01` (e.g., `01P00A411800001`)

### Method 2: Physical Label

1. Check the bottom or back of the printer
2. Look for a label with a QR code
3. The serial number is printed below or next to the QR code

### Method 3: Bambu Studio

1. Open **Bambu Studio**
2. Go to **Devices** tab
3. Right-click your printer → **View Device Info**
4. Serial number is displayed

### Method 4: Bambu Handy App

1. Open the **Bambu Handy** app
2. Select your printer
3. Tap **Settings** (⚙️)
4. Navigate to **Device Info** or **About**
5. Serial number is listed

### Serial Number Format

Bambu Lab serial numbers follow this format:
```
01P00A411800001
││├───┤├─────┤
││  │    └─ Unit number
││  └────── Production batch
│└───────── Model code
└────────── Manufacturer code (01 = Bambu Lab)
```

**Common Model Codes:**
- `P1S` = P1S printer
- `X1C` = X1 Carbon
- `A1` = A1 Mini

## Configuration Example

Once you have all three pieces of information:

```yaml
Printer Name: Farm P1S #1
IP Address: 192.168.1.100
Access Code: 12345678
Serial Number: 01P00A411800001
```

Enter these into the Bambu Farm Monitor setup wizard.

## Troubleshooting

### Can't Find IP Address

**Problem:** Printer not showing in router DHCP list

**Solutions:**
1. Ensure printer is connected to Wi-Fi (check touchscreen status)
2. Restart the printer
3. Verify you're checking the correct network (2.4GHz vs 5GHz)
4. Check if printer is on a guest network

### MQTT Option Not Available

**Problem:** No MQTT or LAN Access option in printer settings

**Solutions:**
1. Update printer firmware to latest version
2. Ensure you're in **Settings** → **Network** (not other settings)
3. Some early firmware versions may not support MQTT

### Access Code Not Working

**Problem:** Authentication fails with correct access code

**Solutions:**
1. Verify you're using the IP address, not hostname
2. Double-check the code (easy to confuse 0/O and 1/I)
3. Ensure MQTT is enabled on the printer
4. Try regenerating the access code

### Serial Number Not Found

**Problem:** Can't locate serial number

**Solutions:**
1. Check original packaging - often printed on box
2. Contact Bambu Lab support with purchase receipt
3. Serial numbers are optional - the system works without them, but status updates may be less reliable

## Next Steps

Once you have your printer information:
- **[First Time Setup](First-Time-Setup.md)** - Complete the setup wizard
- **[Printer Configuration](Printer-Configuration.md)** - Add your printers
- **[MQTT Connection Problems](MQTT-Connection-Problems.md)** - Troubleshoot connection issues