# Plustek SecureScan X-Mini

The Plustek SecureScan X-Mini can be used with V5iD to scan and verify identity documents.

This guide explains how to prepare a Windows computer so that V5iD can communicate with the scanner.

No programming or technical knowledge is required.
## 1. Download the Plustek SDK

Before connecting the scanner to V5iD, download the Plustek SDK:<br/>
[Download Plustek SDK](https://github.com/aviswpm/PlustekSDK)<br/>
The Plustek SDK provides the software required for applications such as V5iD to communicate with Plustek scanners. Plustek provides both a Windows SDK and a Web-based SDK.

Which file should I download?

On the Plustek SDK GitHub page, find the latest:

**PlustekSDK_LDSetup_..._x64.exe**

For a typical modern Windows computer, use the x64 version.

> If you are unsure which version to use, use the x64 installer on a standard modern Windows 10 or Windows 11 computer.

## 2. Install the Plustek Scanner Driver

Make sure the Plustek scanner driver for your SecureScan X-Mini is installed.

Connect the scanner to the Windows computer and turn it on.

The Plustek SDK documentation specifically requires the compatible scanner driver to be installed and the scanner connected before installing the SDK.

## 3. Install the Plustek SDK

Open the file you downloaded:

**PlustekSDK_LDSetup_..._x64.exe**

Follow the instructions shown by the installer.

You can normally keep the default installation options.

When the installation is finished, continue to the next step.

## 4. Make Sure WebScan2 Is Running

This step is required for V5iD.

V5iD communicates with the Plustek scanner through Plustek's web scanning software.

Make sure **WebScan2** is running before opening the scanner in V5iD.

### How to check WebScan2

Look at the bottom-right corner of Windows, near the clock.

First click the ^ arrow to show hidden icons.

Look for the **WebScan2/Plustek** icon. 
<img width="35" height="29" alt="Screenshot 2026-10-02 152547" src="https://github.com/user-attachments/assets/58c15003-8263-4e13-9d3b-446b68964a78" />

If you see it, **WebScan2** is running.

If you do not see it:

1. Open the Windows **Start** menu.
2. Type **WebScan2**.
3. Open **WebScan2**.
4. Wait a few seconds for it to start.

**Important**: Keep WebScan2 running while using the Plustek scanner with V5iD.

## 5. Start WebScan2 Automatically

We recommend allowing WebScan2 to start automatically when Windows starts.

Open:

**Windows Settings → Apps → Startup**

Find **WebScan2** and turn it **On**.

This will help ensure that the scanner is ready whenever the computer is restarted.

## 6. Connect the Plustek Scanner

Connect the SecureScan X-Mini to the computer using the USB cable.

Make sure:

* The scanner is powered on.
* The USB cable is connected.
* Windows recognizes the scanner.
* WebScan2 is running.

Wait a few seconds before continuing.

## 7. Open the V5iD Device Page

Open the V5iD Plustek device page:

[V5iD Plustek Devices](https://device.v5id.net/manufacturer/plustek)

Select the **SecureScan X-Mini** and follow the V5iD integration instructions.

The SecureScan X-Mini is currently listed by V5iD as a **Tested by V5iD** device.

## Troubleshooting

V5iD cannot find the scanner

Check the following:

**1. Is the scanner connected?**

Make sure the USB cable is securely connected.

**2. Is the scanner turned on?**

Make sure the scanner has power.

**3. Is the Plustek driver installed?**

The scanner driver must be installed before the scanner can be used.

**4. Is WebScan2 running?**

This is especially important.

Look near the Windows clock for the WebScan2 icon.

If it is not running, start WebScan2 from the Windows Start menu.

**5. Restart WebScan2**

If WebScan2 is running but V5iD cannot find the scanner:

1. Close WebScan2.
2. Start WebScan2 again.
3. Wait a few seconds.
4. Return to V5iD.
5. Try the scan again.

**6. Reconnect the scanner**

Disconnect the USB cable.

Wait about 10 seconds.

Reconnect the scanner and wait for Windows to recognize it.

Make sure WebScan2 is running and try again.

**7. Restart Windows**

If the scanner still does not work, restart the computer.

After Windows starts:

1. Connect the scanner.
2. Make sure WebScan2 is running.
3. Open V5iD.
4. Try the scan again.

### Quick Setup Checklist

Before using the Plustek scanner with V5iD:

- [ ] Plustek SecureScan X-Mini is connected
- [ ] Scanner is powered on
- [ ] Plustek scanner driver is installed
- [ ] Plustek SDK is installed
- [ ] WebScan2 is installed
- [ ] WebScan2 is running
- [ ] WebScan2 starts automatically with Windows
- [ ] V5iD can see the scanner

### The important part

The connection works like this:

**Plustek Scanner → Plustek Driver → WebScan2 → V5iD**

If WebScan2 is not running, V5iD may not be able to communicate with the scanner.

Installation Video

You can also watch the Plustek SDK installation video:

[Watch the Plustek SDK Installation Video](https://www.youtube.com/watch?v=7xqiNEF2TR0)

### More Information

[V5iD Plustek Devices](https://device.v5id.net/manufacturer/plustek)

[Plustek SDK on GitHub](https://github.com/aviswpm/PlustekSDK)

The official Plustek SDK repository contains the SDK installers and documentation.
