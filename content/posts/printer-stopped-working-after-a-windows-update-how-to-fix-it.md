---
title: Printer Stopped Working After Windows Update? How to Fix It
date: 2027-01-12T23:00:00.000+08:00
authors: Andrew Yeung
featured_image: /blog/images/printer-windows-update.png
description: Printer stopped working after a Windows update? Learn why updates
  break printing and how to fix it, including errors 0x000003e3 and 0x0000011b.
tags:
  - Windows Printing
  - Windows Update
  - printer problem
  - troubleshooting printer
---
{{< embedImage image="/blog/images/printer-windows-update.png" alt="Printer Stopped Working After Windows Update? How to Fix It" title="Printer Stopped Working After Windows Update? How to Fix It" alignment="center" >}}

Your printer worked fine yesterday. Then Windows installed an update overnight, and now nothing prints. Maybe the printer shows as offline, maybe jobs disappear without printing, or maybe Windows shows an error such as 0x000003e3. Printing problems after a Windows update are common, and they've affected Windows 10 and Windows 11 users many times over the years.

The good news is that most of them can be fixed in a few minutes without a technician. This guide explains why updates can break printing, how to check whether Microsoft has already released a fix, and the steps that get most printers working again.

## **Why Can a Windows Update Stop Your Printer From Working?**

Windows updates change parts of the system that printing depends on. A printer can stop working after an update for several reasons:

* **A bug in the update:** Sometimes an update has a printing bug that Microsoft fixes in a later update.
* **A changed or replaced driver:** Windows Update can install its own version of a printer driver, which may not work as well as the one from your printer maker.
* **Security changes:** Updates sometimes tighten how Windows connects to shared or network printers, which can block older setups.
* **Reset settings:** An update can change your default printer or printer settings.
* **A stalled Print Spooler:** The Windows service that handles printing may not restart cleanly after the update.

## **Has Microsoft Already Fixed It?**

Before you change anything, check whether the problem is a known bug. Microsoft lists known problems for each version of Windows on its **Windows release health** page and in the notes for each update.

A recent example: some of the November 2026 Windows security updates caused certain documents to fail to print. The problem showed up when printing from Word and some other apps, in documents with images that render at zero width or height. Microsoft fixed it in the December 8, 2026 updates: **KB5135566** for Windows 11 (versions 24H2, 25H2, and 26H2) and **KB5134642** for Windows 10.

So the first fix is often simply to install the latest update:

1. Go to **Settings > Windows Update**.
2. Click **Check for updates** and install everything available, including optional updates that mention printing.
3. Restart your computer, even if Windows doesn't ask you to.

## **How Do You Fix a Printer After a Windows Update?**

If your printer still doesn't work after the latest update, try these fixes in order. Test printing after each one.

### **1. Restart the Printer and the Computer**

Turn the printer off and unplug it for a minute. Restart your computer. Then turn the printer back on. This clears many problems that come from the update process itself.

### **2. Check the Printer Status and Default Printer**

1. Go to **Settings > Bluetooth & devices > Printers & scanners** and select your printer.
2. Click **Open print queue**, open the **Printer** menu, and make sure **Use Printer Offline** and **Pause Printing** aren't checked.
3. Back on the **Printers & scanners** page, check whether **Let Windows manage my default printer** is on. If Windows keeps choosing the wrong printer, turn it off, then select your printer and click **Set as default**.

### **3. Restart the Print Spooler**

1. Press **Windows + R**, type **services.msc**, and press Enter.
2. Right-click **Print Spooler** and choose **Restart**.
3. Make sure its **Startup type** is **Automatic**.

If jobs still won't clear, see our guide on [fixing a print spooler that isn't working](https://www.compandsave.com/blog/posts/print-spooler-not-working-fix-errors-and-start-printing-again.html).

### **4. Reinstall the Printer With the Maker's Driver**

If the update replaced or broke your printer driver, a clean reinstall usually fixes it.

1. In **Printers & scanners**, select your printer and click **Remove**.
2. Download the latest full driver for your exact model from your printer maker's website: HP, Epson, Canon, Brother, or others.
3. Run the installer and follow the steps to add the printer again.
4. Print a test page.

Using the maker's installer, rather than letting Windows pick a driver, gives you the full set of features and settings for your printer.

### **5. Roll Back the Driver**

If the problem started with a driver that Windows Update installed, you can go back to the previous one.

1. Right-click the **Start** button and open **Device Manager**.
2. Open **View** and select **Show hidden devices**, then expand **Print queues** or **Printers**.
3. Right-click your printer, select **Properties**, and open the **Driver** tab.
4. Click **Roll Back Driver** if it's available.

### **6. Check Windows Protected Print Mode**

Windows 11 version 24H2 added a setting called **Windows protected print mode**. When it's on, Windows uses only its own built-in print support and removes printers that need a third-party driver. Printers that are Mopria certified keep working, but many older printers don't.

Go to **Settings > Bluetooth & devices > Printers & scanners** and look for **Windows protected print mode**. If it's on and your printer disappeared, turning it off and reinstalling the printer brings it back. If your workplace manages your computer, ask your IT team before you change it.

### **7. Uninstall the Update as a Last Resort**

If your printer worked right before a specific update and nothing else helps, you can remove the update while you wait for a fix.

1. Go to **Settings > Windows Update > Update history**.
2. Scroll down and click **Uninstall updates**.
3. Find the most recent update and click **Uninstall**, then restart.

Uninstalling a security update leaves your computer without its protections, so only do this for a short time. Pause updates for a week or two, then install the next update once Microsoft fixes the problem.

## **What Do Common Windows Printer Error Codes Mean?**

Some printing problems after an update come with an error code. Here are the most common ones:

| Error code | What it usually means | What to try |
|---|---|---|
| 0x000003e3 | The print operation failed, often because of a driver or spooler problem | Restart the Print Spooler, then reinstall the printer with the maker's driver |
| 0x0000011b | Windows can't connect to a printer shared from another computer | Install the latest updates on both computers, then reinstall the shared printer |
| 0x00000709 | Windows can't set the default printer | Turn off **Let Windows manage my default printer**, then set the default again |
| 0x00000bc4 | No printers were found | Add the printer manually by its IP address |

### **Fixing Error 0x000003e3**

This error usually points to a driver or spooler problem, and it often appears after an update. Restart the Print Spooler first. If that doesn't help, remove the printer, install the latest driver from your printer maker, and add it again. Some security software can also block printing, so check whether yours was updated at the same time.

### **Fixing Error 0x0000011b**

This error appears when you print to a printer that's shared from another Windows computer or a print server. It's caused by security changes in how Windows connects to shared printers. Make sure both computers have the latest Windows updates, then remove and re-add the shared printer. If you can, connect directly to the printer over your network by its IP address instead of through another computer. In an office, ask whoever manages the print server.

### **Adding a Printer by IP Address**

If Windows can't find your network printer after an update, add it directly:

1. Print a network configuration page from the printer to find its IP address.
2. In **Printers & scanners**, click **Add device**, then **Add manually**.
3. Choose **Add a printer using an IP address or hostname**, and enter the address.

Our guide on [how to set or change a printer's IP address](https://www.compandsave.com/blog/posts/how-to-set-or-change-ip-address-on-printer-windows-mac.html) shows how to find it and keep it from changing.

## **What About Printer Firmware Updates?**

Not every update that breaks printing comes from Windows. Printers update their own firmware too, sometimes automatically. If your printer suddenly rejects compatible or remanufactured cartridges, a printer firmware update is the more likely cause. See our guides on [HP firmware that blocks non-HP cartridges](https://www.compandsave.com/blog/posts/hp-firmware-blocks-non-hp-ink-cartridges-causes-easy-fixes.html) and [how Brother firmware updates affect non-OEM cartridges](https://www.compandsave.com/blog/posts/how-brother-printer-firmware-update-affects-non-oem-cartridges.html), and read [should you upgrade printer firmware](https://www.compandsave.com/blog/posts/should-you-upgrade-printer-firmware-read-before-you-regret.html) before you install the next one.

## **How Can You Avoid Printing Problems After Future Updates?**

A few habits make the next update less disruptive:

* **Keep your printer maker's driver installer handy** so you can reinstall quickly.
* **Reserve your printer's IP address** in your router so Windows can always find it.
* **Check Windows release health** before installing a big update on a computer you rely on for printing.
* **Pause updates for a few days** before an important deadline, then install them once you're done.
* **Keep a spare way to print**, such as printing from your phone, for urgent jobs.

If your printer keeps going offline after updates, our guide on [how to fix printer offline problems](https://www.compandsave.com/blog/posts/how-to-fix-printer-offline-problem-guide-2024-compandsave.html) has more steps.

## **Conclusion**

When your printer stops working after a Windows update, start by installing the latest update, because Microsoft often fixes printing bugs quickly. In late 2026, for example, the December updates fixed the November printing bug. Then restart everything, clear the queue, restart the Print Spooler, and reinstall the printer with the maker's driver. Check Windows protected print mode if your printer disappeared, and only uninstall an update as a last resort.

These steps get most printers working again in a few minutes. If yours still won't print, contact your printer maker's support, and ask whether a newer driver is coming for your version of Windows.

## **Frequently Asked Questions**

### **Why Did My Printer Stop Working After a Windows Update?**

The update may have a printing bug, may have replaced your printer driver, or may have changed a security or printer setting. Install the latest Windows update first, since it often contains the fix, then restart the Print Spooler and reinstall the printer with the driver from your printer maker.

### **Should I Uninstall a Windows Update to Fix My Printer?**

Only as a last resort. Uninstalling a security update removes its protections. Try the latest update, the Print Spooler, and a driver reinstall first. If you do uninstall an update, pause updates for a short time and reinstall them once Microsoft releases a fix.

### **How Do I Fix Printer Error 0x000003e3 on Windows?**

Restart the Print Spooler service, then remove the printer and reinstall it with the latest driver from your printer maker. If the error started after an update, install the newest Windows update too. If you use security software, check that it isn't blocking printing.

## **Related Articles:**

[Print Spooler Not Working? Fix Errors and Start Printing Again](https://www.compandsave.com/blog/posts/print-spooler-not-working-fix-errors-and-start-printing-again.html)

[Printer Is in an Error State? How to Fix It Fast](https://www.compandsave.com/blog/posts/printer-is-in-an-error-state-how-to-fix-it-fast.html)

[Should You Upgrade Printer Firmware? Read Before You Regret!](https://www.compandsave.com/blog/posts/should-you-upgrade-printer-firmware-read-before-you-regret.html)
