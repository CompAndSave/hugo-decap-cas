---
title: HP Printer Not Printing? Causes and Fixes That Work
date: 2026-12-29T23:00:00.000+08:00
authors: Andrew Yeung
featured_image: /blog/images/hp-printer-not-printing.png
description: HP printer not printing? Learn how to fix offline status, stuck
  jobs, cartridge errors, Instant Ink problems, and blank pages on HP printers.
tags:
  - HP Printer
  - HP Printer Not Printing
  - printer problem
  - troubleshooting printer
---
{{< embedImage image="/blog/images/hp-printer-not-printing.png" alt="HP Printer Not Printing? Causes and Fixes That Work" title="HP Printer Not Printing? Causes and Fixes That Work" alignment="center" >}}

You click Print and your HP printer does nothing. The job sits in the queue, the printer says it's ready but stays silent, or a cartridge message stops everything. An HP printer not printing is one of the most common printer problems, and the cause is usually simple once you know where to look.

The fix depends on where the problem is. Sometimes your computer can't reach the printer. Sometimes the printer itself is waiting on ink, paper, or a cartridge it won't accept. This guide helps you figure out which one it is, then walks you through the fixes in order, from the quickest checks to the less common ones.

## **Why Is Your HP Printer Not Printing?**

Your HP printer usually stops printing for one of these reasons:

* **The printer is offline or paused:** Windows may have set the printer to offline or paused and is holding your jobs.
* **A stuck print job:** One failed job can block everything behind it in the queue.
* **The wrong printer is selected:** Your computer may be sending the job to an old or duplicate printer entry.
* **A Wi-Fi problem:** After a router restart, the printer may have dropped off the network or changed its IP address.
* **A cartridge problem:** The printer may not recognize a cartridge, may block a non-HP cartridge after a firmware update, or may think a cartridge is empty.
* **Instant Ink:** If you cancel HP Instant Ink or a payment fails, the Instant Ink cartridges in your printer stop working.
* **Clogged print head nozzles:** The printer runs but prints blank or faded pages.
* **A driver problem:** A damaged or outdated driver can stop jobs from reaching the printer.

Before you change any settings, look at the printer's control panel. A message, a blinking light, or an error code tells you what the printer is waiting for, so start there.

## **What Should You Check First?**

Start with these quick checks:

1. Make sure the printer is on and the control panel isn't showing an error.
2. Check that paper is loaded and the input tray is pushed all the way in.
3. Close the ink access door and every cover firmly.
4. Check the connection. For USB, plug the cable straight into the computer. For Wi-Fi, make sure the printer and computer are on the same network.
5. Print a test page or a printer status report from the printer's control panel. On many HP printers, it's under **Settings**, **Tools**, or **Reports**.

That last step tells you where the problem is. If the printer can print its own report, the printer works and the problem is between your computer and the printer, so go to the next section. If it can't, the problem is in the printer itself, so skip ahead to the cartridge and print quality sections. Our guide on [how to print a test page](https://www.compandsave.com/blog/posts/how-to-print-test-page-on-windows-and-mac.html) can help.

## **How Do You Fix an HP Printer That Won't Print From Your Computer?**

If the printer prints its own report but ignores your computer, work through these fixes in order. Test after each one.

### **1. Turn Off "Use Printer Offline" and "Pause Printing"**

1. Go to **Settings > Bluetooth & devices > Printers & scanners** and select your HP printer.
2. Click **Open print queue**.
3. Open the **Printer** menu and remove the check next to **Use Printer Offline** and **Pause Printing**.

If your HP printer keeps going offline, see our guide on [how to fix an HP printer offline on Windows and Mac](https://www.compandsave.com/blog/posts/how-to-fix-hp-printer-offline-on-windows-and-mac.html).

### **2. Clear the Print Queue and Restart the Print Spooler**

In the print queue window, cancel every job. If jobs won't clear, restart the Windows Print Spooler service:

1. Press **Windows + R**, type **services.msc**, and press Enter.
2. Right-click **Print Spooler** and choose **Restart**.

Our guide on [fixing a print spooler that isn't working](https://www.compandsave.com/blog/posts/print-spooler-not-working-fix-errors-and-start-printing-again.html) explains what to do if the queue still won't clear.

### **3. Run HP's Diagnose & Fix Tool**

HP's own app includes a **Diagnose & Fix** tool that checks for connection problems, print queue errors, and driver issues, and fixes many of them automatically.

1. Open the HP app (HP Smart on many computers) and select your printer.
2. Click **Diagnose & Fix** and let the scan finish before you close the app.
3. If printing still fails, restart the printer and the computer, then run the tool again.

### **4. Choose the Right Printer and Set It as Default**

Look at the printer name in the print dialog before you click Print. If you see two entries, such as "HP OfficeJet Pro 9010" and "HP OfficeJet Pro 9010 (Copy 1)," one of them may be linked to an old connection. Choose the one that's ready, then set it as your default printer in **Printers & scanners**.

### **5. Reconnect the Printer to Wi-Fi**

Wireless HP printers often stop printing after a router restart or a Wi-Fi password change.

* Turn the printer and router off for about a minute. Turn the router on first, then the printer.
* Print a wireless network test report from the printer's control panel to check its connection and IP address.
* If the printer isn't connected, run the wireless setup again from the control panel or the HP app.

If the printer asks for a PIN, our guide on [where to find the WPS PIN on an HP printer](https://www.compandsave.com/blog/posts/wps-pin-hp-printer-where-to-find-it-how-to-fix-errors.html) can help. You can also read our guide on [connecting an HP printer to Wi-Fi](https://www.compandsave.com/blog/posts/connecting-hp-printer-to-wifi-steps-troubleshooting-tips.html).

### **6. Reinstall the HP Driver**

If nothing else works, remove the printer from **Printers & scanners**, then download and install the latest full driver for your exact model from HP's support website. On a Mac, remove the printer in **System Settings > Printers & Scanners** and add it again. Restart your computer and print a test page.

## **What If Your HP Printer Won't Print Because of a Cartridge?**

Cartridge messages are one of the most common reasons an HP printer stops printing. Here's how to handle the main ones.

### **1. "Cartridge Problem" or "Incompatible Cartridge"**

1. Open the ink access door and wait for the carriage to stop.
2. Remove the cartridge and check that the protective tape is gone.
3. Gently wipe the copper contacts on the cartridge with a dry, lint-free cloth.
4. Push the cartridge back in until it clicks, and close the door.

If the message stays, read our guides on [HP cartridge problems](https://www.compandsave.com/blog/posts/hp-cartridge-problem-solve-it-today-with-these-proven-fixes.html) and [HP printers that say a cartridge is incompatible](https://www.compandsave.com/blog/posts/hp-printer-says-cartridge-incompatible-try-these-real-fixes.html).

### **2. The Printer Stopped Accepting Non-HP Cartridges**

HP uses firmware updates and a feature it calls Dynamic Security to check cartridge chips. After some updates, printers that used to accept compatible or remanufactured cartridges start rejecting them. If this happened right after an update, see our guide on [HP firmware that blocks non-HP ink cartridges](https://www.compandsave.com/blog/posts/hp-firmware-blocks-non-hp-ink-cartridges-causes-easy-fixes.html) and [how to disable HP printer firmware updates](https://www.compandsave.com/blog/posts/how-to-disable-hp-printer-firmware-update-compandsave.html).

HP+ printers, whose model names usually end in "e," are designed to work only with original HP cartridges and need to stay connected to the internet. If you have one, check our guide on [which HP printers require Instant Ink](https://www.compandsave.com/blog/posts/hp-instant-ink-printers-which-models-require-it.html) before you buy cartridges.

### **3. Instant Ink Cartridges Stopped Working**

HP Instant Ink cartridges only work while your subscription is active. If you cancel the plan, or if a payment fails, the printer stops using those cartridges, even if they still have ink. To print again, reactivate the plan or install regular cartridges. Our guide on [using Instant Ink cartridges after cancellation](https://www.compandsave.com/blog/posts/how-to-use-instant-ink-cartridges-after-cancellation.html) explains your options.

### **4. The Printer Says a Cartridge Is Empty**

If a cartridge is out of ink, replace it. Many HP printers let you keep printing in black only or color only when one cartridge runs out, but a missing or failed cartridge stops printing completely. If you need new cartridges, our [HP 67XL combo pack](https://www.compandsave.com/hp/67xl-ink-cartridges/3ym57an-3ym58an-2-combo), [HP 65XL combo pack](https://www.compandsave.com/hp/65xl-ink-cartridges/n9k04an-n9k03an-2-combo), and [HP 952XL set](https://www.compandsave.com/hp/952xl-ink-cartridges/952xl-4-combo) fit many popular models. You can also [find ink and toner for your HP printer by model](https://www.compandsave.com/hp).

## **Why Is Your HP Printer Printing Blank Pages?**

If the printer runs, pulls paper through, and leaves the page blank or faint, the ink isn't reaching the paper.

1. **Check for tape:** New cartridges have a protective strip over the nozzles. Make sure it's fully removed.
2. **Clean the print head:** In the HP app, open **Printer Settings** and look for **Print Quality Tools**, or use the printer's control panel under **Tools** or **Print Quality**. Run **Clean Printhead**, then print a test page. Run a second cleaning only if the first one helped but didn't finish the job, because each cleaning uses ink.
3. **Let the printer rest:** If the printer sat unused for weeks, the ink may have dried. After a cleaning, let it sit for about 30 minutes, then try again.
4. **Replace an old cartridge:** If cleaning doesn't bring the color back, the cartridge may be empty or dried out.

Our guides on [HP print head cleaning](https://www.compandsave.com/blog/posts/hp-printer-head-cleaning-made-easy-remove-clogs-save-ink.html) and [fixing dried-out HP ink](https://www.compandsave.com/blog/posts/hp-ink-dried-out-heres-exactly-how-to-fix-it-in-minutes.html) cover these steps in more detail.

## **What If Your HP LaserJet Won't Print?**

HP LaserJet printers stop for different reasons than inkjets:

* **Toner messages:** When toner is very low, many LaserJets ask whether to continue. Check the printer's **Supply Settings** to choose whether it keeps printing at "Very Low." Once the toner is out, replace the cartridge.
* **Toner not recognized:** Remove the cartridge, check that all packing material and the sealing tape are gone, and reinstall it firmly.
* **Paper jams:** Clear any jammed paper from the input tray, the toner area, and the rear door.

If your LaserJet prints with smudges or streaks, see our guide on [HP fuser replacement](https://www.compandsave.com/blog/posts/hp-printer-fuser-replacement-guide-fix-smudged-prints-fast.html).

## **How Can You Keep Your HP Printer Printing Reliably?**

A few simple habits prevent most of these problems:

* **Turn the printer off with its power button:** This parks and caps the print head so the ink doesn't dry out.
* **Print regularly:** Print at least one color page a week on an inkjet.
* **Reserve the printer's IP address** in your router so it doesn't drop offline after a restart.
* **Think before updating firmware:** Some HP updates change how the printer treats non-HP cartridges. Read [should you upgrade printer firmware](https://www.compandsave.com/blog/posts/should-you-upgrade-printer-firmware-read-before-you-regret.html) first.
* **Keep a spare set of cartridges** so an empty cartridge doesn't stop an important job.

## **Conclusion**

When your HP printer is not printing, start with the control panel and a test page from the printer itself. If the test page prints, the fix is on your computer: turn off offline mode, clear the queue, run HP's Diagnose & Fix, choose the right printer, and check the Wi-Fi. If it doesn't print, look at the cartridges: reseat them, check for firmware or Instant Ink problems, and clean the print head if pages come out blank.

Most HP printing problems are solved with one of these steps. If your printer still won't print after you've tried them all, contact HP support or a repair technician to check for a hardware fault.

## **Frequently Asked Questions**

### **Why Is My HP Printer Not Printing When It Says Ready?**

The printer is working, but the job isn't reaching it. Check that Windows hasn't set the printer to offline or paused, clear any stuck jobs, and make sure you selected the right printer and not a "(Copy 1)" duplicate. HP's Diagnose & Fix tool in the HP app can find and fix most of these problems automatically.

### **Why Did My HP Printer Stop Printing After I Changed the Ink?**

The new cartridge may still have its protective tape, may not be seated fully, or may not be recognized by the printer's firmware. Remove it, take off any tape, wipe the contacts, and push it back in until it clicks. If the printer recently updated its firmware, it may be blocking non-HP cartridges.

### **Can I Print With Only One Ink Cartridge in My HP Printer?**

Many HP inkjet printers can print with just the black or just the color cartridge if the other one runs out, using a mode HP calls single-cartridge mode. Both cartridges still need to be installed on most models. Print quality and speed may drop until you replace the empty cartridge.

## **Related Articles:**

[HP Firmware Blocks Non-HP Ink Cartridges: Causes & Easy Fixes](https://www.compandsave.com/blog/posts/hp-firmware-blocks-non-hp-ink-cartridges-causes-easy-fixes.html)

[How to Fix HP Printer Offline on Windows and Mac](https://www.compandsave.com/blog/posts/how-to-fix-hp-printer-offline-on-windows-and-mac.html)

[Printer Is in an Error State? How to Fix It Fast](https://www.compandsave.com/blog/posts/printer-is-in-an-error-state-how-to-fix-it-fast.html)
