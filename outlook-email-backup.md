# How To Backup Outlook Data In a Non-Obtrusive Way

When we back up customer data, it is possible to do so without needing to log into a customer device and distract from their day to day duties.
### 1) download the outlook client in the Windows Sandbox

1. Install Winget in the sandbox
	 `$progressPreference = 'silentlyContinue'; Install-PackageProvider -Name NuGet -Force | Out-Null; Install-Module -Name Microsoft.WinGet.Client -Force -Repository PSGallery | Out-Null; Repair-WinGetPackageManager -AllUsers`
2. Install Microsoft office with winget `winget install Microsoft.Office --source winget`
3. authenticate with the users credentials 
4. Click "File" > Account Settings > Account Settings > Select the Account > "Change" 
5. Drag the slider as far over as you want to export (If you want all data, drag all the way to the right)
6. Click through menu, when prompted, restart Outlook
7. click "send and receive"
8. Sort mail by the oldest, wait for the oldest mail to stop populating (may take several hours)

### 8) **Export the Data to PST**

Once all emails are fully synced (oldest emails loaded):

1. In Outlook, go to **File** → **Open & Export** → **Import/Export**.
2. Choose **"Export to a file"** → **Next**.
3. Select **"Outlook Data File (.pst)"** → **Next**.
4. Select the **top-level mailbox folder** (usually the email address or "Outlook Data File").
    - Check **"Include subfolders"**.
5. Click **Next**.
6. Choose a save location:
    - In Windows Sandbox, save to a **shared folder** or **network location** accessible from the host machine (e.g., \\tsclient\C\Backups\ or a mapped drive).
    - Or save locally in Sandbox and copy out later.
7. Optional: Set a **password** for the PST (recommended for customer data).
8. Click **Finish**.

> **Note**: Large mailboxes (50GB+) may take 30–90 minutes to export.

---

### 9) **Verify the PST File**

1. After export completes, **note the file size**.
2. Open the PST in Outlook (File → Open & Export → Open Outlook Data File) to confirm:
    - All folders are present.
    - Emails, calendar, contacts, etc., are intact.
3. Spot-check oldest and newest items.

---

### 10) **Securely Transfer the PST Out of Sandbox**