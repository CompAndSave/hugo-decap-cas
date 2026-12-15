---
title: Printer Is in an Error State? How to Fix It Fast
date: 2026-12-22T23:00:00.000+08:00
authors: Andrew Yeung
featured_image: /blog/images/printer-is-in-an-error-state.png
description: Printer in an error state? Learn what the message means and how to
  fix it on Windows and Mac for HP, Epson, Canon, and Brother printers.
tags:
  - Printer Error State
  - printer problem
  - troubleshooting printer
  - Windows Printing
---
{{< embedImage image="/blog/images/printer-is-in-an-error-state.png" alt="Printer Is in an Error State? How to Fix It Fast" title="Printer Is in an Error State? How to Fix It Fast" alignment="center" >}}

You try to print and Windows tells you the "Printer is in an error state." There's no error code and no explanation, just a stalled print job. It's one of the most common printer messages on Windows, and it shows up on HP, Epson, Canon, and Brother printers alike.

The message is vague because it's a catch-all. Windows shows it whenever the printer reports a problem or stops answering, whatever the reason. That means the fix can be as simple as adding paper or as involved as reinstalling the driver. This guide walks you through the causes and the fixes in order, from the quickest checks to the deeper ones.

## **What Does "Printer Is in an Error State" Mean?**

"Printer is in an error state" means Windows can't hand your print job to the printer, either because the printer reported a problem or because the computer lost track of it. The cause is usually one of these:

* **A problem at the printer:** A paper jam, an empty tray, an open cover, or an ink or toner warning stops the printer.
* **A connection problem:** A loose USB cable, a printer that dropped off Wi-Fi, or a printer whose IP address changed.
* **A stuck print queue:** One failed job can freeze the queue and put the printer in an error state.
* **The Print Spooler service:** The Windows service that manages print jobs has stalled.
* **A driver problem:** The driver is damaged, outdated, or was changed by a Windows update.
* **A printer port problem:** The printer was added on a port that no longer matches how it's connected.

On a Mac, you may see a similar message in the printer's queue, such as an error status next to the job or a note that the printer isn't responding. The causes are the same, and the Mac fixes are near the end of this guide.

## **What Should You Check First?**

Start at the printer. Many error states are the printer telling Windows that it needs something.

1. Look at the printer's display or lights. A message, a support code, or a blinking light tells you exactly what's wrong.
2. Check for paper. Make sure the tray you're printing from is loaded and pushed all the way in.
3. Clear any paper jam, including small torn pieces inside the printer.
4. Close every cover and the scanner lid firmly.
5. Check the ink or toner. An empty or unrecognized cartridge stops many printers.
6. Turn the printer off, unplug it for about a minute, then plug it in and turn it back on. Restart your computer too.

If the printer shows a specific error, deal with that first. Our guides on the [Epson red light blinking](https://www.compandsave.com/blog/posts/epson-printer-red-light-blinking-problem-ways-to-fix-it-fast.html), [Canon printer errors](https://www.compandsave.com/blog/posts/top-fixes-for-canon-printer-errors-easy-guide-to-clear-code.html), and [HP printer error codes](https://www.compandsave.com/blog/posts/fix-hp-printer-code-errors-fast-easy-solutions-inside.html) can help.

## **How Do You Fix "Printer Is in an Error State" on Windows?**

If the printer looks fine but Windows still shows an error state, work through these fixes in order. Try printing after each one.

### **1. Check the Connection**

* **USB:** Unplug the cable at both ends, then plug it back in. Plug it straight into the computer, not into a USB hub, and try a different port or cable if you have one.
* **Wi-Fi:** Make sure the printer is connected to the same network as your computer. Print a network configuration page from the printer's menu to see its network name and IP address. If the printer isn't connected, run its wireless setup again.

If your printer keeps dropping off the network, read our [printer offline guide](https://www.compandsave.com/blog/posts/how-to-fix-printer-offline-problem-guide-2024-compandsave.html).

### **2. Clear the Print Queue and Set the Printer Online**

1. Go to **Settings > Bluetooth & devices > Printers & scanners**, select your printer, and click **Open print queue**.
2. Cancel every job in the list.
3. Open the **Printer** menu. If **Use Printer Offline** or **Pause Printing** is checked, click it to remove the check.

Our guide on [how to clear the printer queue](https://www.compandsave.com/blog/posts/how-to-clear-printer-queue-on-windows-mac-compandsave-1.html) shows each step with Windows and Mac.

### **3. Restart the Print Spooler**

The Print Spooler is the Windows service that holds jobs and sends them to the printer. When it stalls, every printer can show an error state.

1. Press **Windows + R**, type **services.msc**, and press Enter.
2. Find **Print Spooler** in the list.
3. Right-click it and choose **Restart**. If the status is blank, choose **Start**.
4. Double-click **Print Spooler** and make sure the **Startup type** is **Automatic**.

If jobs still won't clear, stop the spooler, delete the files in the **C:\Windows\System32\spool\PRINTERS** folder (not the folder itself), then start the spooler again. Our guide on [fixing a print spooler that isn't working](https://www.compandsave.com/blog/posts/print-spooler-not-working-fix-errors-and-start-printing-again.html) explains this in detail.

### **4. Run the Printer Troubleshooter**

Windows has a built-in printer troubleshooter that can find and fix common problems. On Windows 11, open the **Get Help** app and search for "printer troubleshooter," or look under **Settings > System > Troubleshoot > Other troubleshooters**. Microsoft has been moving its troubleshooters into Get Help, so where you find it depends on your version of Windows.

Your printer maker's own tool often finds more:

* **HP:** The **Diagnose & Fix** tool in the HP Smart app.
* **Brother:** The **Network Connection Repair Tool** in Brother Utilities.
* **Canon:** The **Canon IJ Status Monitor**, which shows the printer's exact error.
* **Epson:** The **Epson Status Monitor**, which does the same for Epson printers.

### **5. Update or Reinstall the Printer Driver**

A damaged driver, or one changed by a Windows update, is a common cause.

1. In **Printers & scanners**, select the printer and click **Remove**.
2. Download the latest full driver for your exact model from the printer maker's support website.
3. Install it, then add the printer again.

If the error started right after a Windows update, check your printer maker's site for a newer driver first. Updates sometimes need a matching driver.

### **6. Check the Printer Port**

Network printers are often added on a "WSD" port, which can lose track of the printer. Switching to a standard TCP/IP port that uses the printer's IP address often fixes repeated error states.

1. In **Printers & scanners**, select the printer and open **Printer properties**.
2. Go to the **Ports** tab.
3. If the checked port starts with **WSD**, click **Add Port**, choose **Standard TCP/IP Port**, and enter the printer's IP address from its network configuration page.
4. Make sure the new port is checked, then click **Apply**.

For this to keep working, reserve the printer's IP address in your router settings so it doesn't change. Our guide on [how to set or change a printer's IP address](https://www.compandsave.com/blog/posts/how-to-set-or-change-ip-address-on-printer-windows-mac.html) shows you how.

## **How Do You Fix a Printer Error State on a Mac?**

On a Mac, try these steps in order:

1. Open **System Settings > Printers & Scanners**, select the printer, and click **Printer Queue**. Delete any stuck jobs and click **Resume** if the printer is paused.
2. Remove the printer (select it and click the minus button or **Remove Printer**), then add it again.
3. If nothing else works, reset the printing system. In **Printers & Scanners**, Control-click the printer list and choose **Reset Printing System**. This removes every printer and its presets, so you'll need to add your printers again afterward.

## **What If the Error Comes Back After You Change the Ink or Toner?**

If your printer goes into an error state every time you install a new cartridge, the printer may not recognize it.

* Remove the cartridge and check that all tape and packing material are gone.
* Reinstall it firmly until it clicks, and make sure each color is in the right slot.
* Wipe the cartridge's copper contacts gently with a dry, lint-free cloth.
* Check whether a recent firmware update changed how the printer treats non-original cartridges.

Our guides on [a printer not recognizing an ink cartridge](https://www.compandsave.com/blog/posts/printer-not-recognizing-ink-cartridge-8-easy-fixes-to-try.html) and [HP firmware that blocks non-HP cartridges](https://www.compandsave.com/blog/posts/hp-firmware-blocks-non-hp-ink-cartridges-causes-easy-fixes.html) cover these fixes. If you need new cartridges, you can find ink and toner for your [HP](https://www.compandsave.com/hp), [Epson](https://www.compandsave.com/epson), [Canon](https://www.compandsave.com/canon), or [Brother](https://www.compandsave.com/brother) printer by model.

## **How Can You Stop Your Printer From Going Into an Error State?**

A few habits keep this message away:

* **Reserve the printer's IP address** in your router so it doesn't change after a restart.
* **Use a standard TCP/IP port** instead of a WSD port for network printers.
* **Keep the driver current** with the latest version from your printer maker.
* **Clear failed jobs right away** so they don't block the queue.
* **Keep paper and spare cartridges on hand** so an empty tray or cartridge doesn't stop an important job.

## **Conclusion**

"Printer is in an error state" sounds serious, but it's usually something simple. Start at the printer: check its display, paper, covers, and ink or toner, and restart it. Then check the connection, clear the print queue, and restart the Print Spooler. If the error keeps coming back, reinstall the driver and switch the printer to a standard TCP/IP port.

Most printers are back to normal after one of these steps. If yours still shows an error state after you've tried them all, contact your printer maker's support to check for a hardware fault.

## **Frequently Asked Questions**

### **Why Does My Printer Say It's in an Error State When Nothing Is Wrong?**

The problem is often on the computer, not the printer. A stuck job in the print queue, a stalled Print Spooler, or a WSD port that lost track of the printer can all trigger the message. Clear the queue, restart the Print Spooler, and check the printer's port in Printer properties.

### **How Do I Get My Printer Out of an Error State?**

Turn the printer off and unplug it for a minute, restart your computer, and clear the print queue. If the error stays, restart the Print Spooler service and reinstall the printer driver. These steps fix most error states.

### **Can a Windows Update Put My Printer in an Error State?**

Yes. A Windows update can replace or break a printer driver or reset printer settings. Download the latest driver for your model from the printer maker's website and reinstall the printer. If the problem started with a specific update, check Microsoft's support pages for a known printing issue.

## **Related Articles:**

[Print Spooler Not Working? Fix Errors and Start Printing Again](https://www.compandsave.com/blog/posts/print-spooler-not-working-fix-errors-and-start-printing-again.html)

[How to Fix Printer Offline Problem](https://www.compandsave.com/blog/posts/how-to-fix-printer-offline-problem-guide-2024-compandsave.html)

[Canon Printer Not Printing? Causes and Fixes That Work](https://www.compandsave.com/blog/posts/canon-printer-not-printing-causes-and-fixes-that-work.html)
