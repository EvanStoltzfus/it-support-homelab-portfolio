# KB-001: Clearing a Stuck Windows 11 Print Queue

**Category:** Hardware & Printers  
**Applies To:** Windows 11 (Local & Shared Network Printers)  
**Estimated Time:** 5 minutes

## Symptoms
* Print jobs remain stuck in **Spooling**, **Deleting**, or **Error** status.
* Canceling the job in Settings does not clear it, blocking other users from printing.

## Prerequisites
* Local Administrator rights on the affected Windows 11 PC or print server.

## Resolution Steps
1. Press **Win + R**, type `services.msc`, and press **Enter**.
2. Scroll down to **Print Spooler**, right-click it, and select **Stop**.
3. Open **File Explorer** and navigate to:  
   `C:\Windows\System32\spool\PRINTERS`
4. Delete all files inside the **PRINTERS** folder (do **not** delete the folder itself).
5. Return to **Services**, right-click **Print Spooler**, and select **Start**.
6. Send a single **Test Page** from **Settings > Bluetooth & devices > Printers & scanners** to confirm printing resumes normally.

## Escalation Criteria
If the queue immediately freezes again, verify the printer driver is up to date and confirm whether a single corrupt PDF is causing the spooler crash. Escalate to Tier 2 if the print server itself drops offline.
