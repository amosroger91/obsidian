# 💾 Omnigo ITI Installation and Troubleshooting Guides

## ❓ What is Omnigo?

Omnigo Software is a leading provider of **public safety, incident reporting, and security management solutions** (often referred to as ITI).

- **Function:** It offers highly configurable software to help law enforcement, security professionals, and other enterprises (like healthcare, education, and gaming) effectively protect people and property.
- **Key Services:** The software helps manage the entire incident lifecycle, including:
  - Dispatch
  - Incident Reporting (Cases)
  - Investigations
  - Security Management (Guard Tours)
  - Property/Evidence Management
- **Goal:** To provide actionable insights through analytics and reporting, allowing organizations to make data-driven decisions to enhance safety and security.

---

## Troubleshooting: 

#### My app won't finish updating

You are probably running across a **VPN** if this is the case.

**The Fix:**
The fix is conceptually pretty easy but logistically pretty complicated sometimes. Basically, you need to copy the "update" from a working workstation and paste it in the program files on your workstation. The problem is you're running across a VPN and if copying the data over that VPN was going to work out, you wouldn't be in this situation in the first place.

1.  On the workstation having issues with the update - right-click the desktop icon for omnigo and **open the containing folder**.
2.  Here you should see a folder named `xxxxx.downloading`. That's the folder you need from a **working workstation**.
3.  `PD-Data` is not a good place to get that; it uses the loop back in some of its config files.
4.  Locate the same folder on a client workstation but **without the `.downloading`** copy it out of program files and **zip it up**.
5.  Now you need to upload that file somewhere you can download it on your problem workstation. I like to use my K&S google drive. You could possibly also use `secureshare.kscomputing.biz`.
6.  Once you have your file downloaded on the problem workstation, unzip it, rename your `xxxx.downloading` folder to `xxxxx.old` and **paste your good copy in there**.
7.  Launch your app and you should be GTG. It may request a relaunch after you first open it.

#### Reinstall

To reinstall the app, the good news 

---

## Points of Contact

* Support Email: support@omnigo.com
- **VBPD's Server Info:** `VBPD-DATA // Port: 5002`
- **CCSD's Server Info:** `app7.omnigo.com // Port: 12121`

- **Licensing Contacts:**
  - CCSD Licensing: Linda, or Omnigo at **866.448.4872**
  - VBPD Licensing: Omnigo at **866.448.4872**
  
- **Account Numbers:**
  - CCSD Acct \#: **1004377**
  - VBPD Acct \#: **1004808**

## 🆕 Installation Guide (VBPD)

- **Download link:** [https://downloads.omnigo.one/iti/](https://downloads.omnigo.one/iti/)
- **Server Address:** `VBPD-DATA.vanburencity.org`
- **Port Number:** `5002`
- **Licensing:** See the list at the bottom of this page.

---

### Additional Info: Separate Instances (e.g., CCSD accessing VBPD)

If you need a separate instance of Omnigo, follow these steps:

1.  Make a new folder in `Program Files (x86)`. Name it something that makes sense (e.g., `ITIPS - CCSD` or `ITIPS - VBPD`).
2.  Copy Files from `ITIPS` to your new folder.
3.  Edit Folder Permissions for your new folder to allow **Full Control for Users**.
4.  Find the config file at: `"C:\Program Files (x86)\ITIPS\<Version>\ITIPS.exe.config"`
5.  Change the following values in the `ITIPS.exe.config`:
    ```xml
    <add key="data.comserver.address" value="VBPD-DATA.vanburencity.org" />
    <add key="data.comserver.port" value="5002" />
    ```
    _Only edit the text after `value=` between the quotation marks (e.g., `"VBPD-DATA.vanburencity.org"` and `"5002"` in this example)._
    _Make sure you use the **FQDN** of the VBPD-DATA server (i.e., `vbpd-data.vanburencity.org`)._
6.  Move back up to the previous folder (The folder that contains `appstart.exe`).
7.  Open `AppStart.exe.config`.
8.  Change the following value:
    `<appFolderName>C:\Program Files (x86)\ITIPS\2023.3.1.17549</appFolderName>`
    _Edit the path to reflect the new folder you created in step 1 (i.e., `C:\Program Files (x86)/ITIPS - CCSD\2023.3.1.17549`)._
9.  At this point Omnigo should load.
10. You may get an error that lets you know that the workstation is not authorized. See the licensing section below.
11. Whomever is doing the licensing will need the **hostname** of the workstation in order to add it to the allow list.

- **VBPD's Server Info:** `VBPD-DATA.vanburencity.org // 5002`
- **CCSD's Server Info:** `app7.omnigo.com // 12121`

- **Licensing Contacts:**
  - CCSD Licensing: Omnigo at **866.448.4872**
  - VBPD Licensing: Omnigo at **866.448.4872**
- **Account Numbers:**

  - CCSD Acct \#: **1004377**
  - VBPD Acct \#: **1004808**

- **To Authorize a Device:** Please follow the instructions on the attached document: `How_to_add_or_remove_workstation_licenses.pdf`
- **Users with Administrative Access for authorizing devices:**
  - Stephen Staggs

---

### Network Note

Additionally, you may need to add `vanburencity.org` in the adapter DNS for it to work.

---

## ☁️ Code Enforcement (Cloud-Based)

_Installed on 3/24/2022_

- **Client ID:** `1102499`
- **Company Name:** `Code Enforcement`
- **Administrator:** `Steve Gunter`
- **Server Name:** `vanburenpd.app.omnigo.one`
- **Comm Port:** `11801`

---

## 🚨 Old Guide: CCSO Installation

**Hold up:** If you are installing ITI for CCSO it's very likely you are also installing ITI for VBPD. I highly recommend installing VBPD first then contacting support to install CCSO. They will need to create a 2nd set of program files and update config files to allow two installations/instances. Make sure you are very clear with the support that you have an existing ITI installation for VBPD and need to install CCSO alongside it.

- **Call ITI:** **866.448.4872** (Be warned long hold times are a thing, I recommend calling them early while you still have stuff to work on while on hold)
- IVR will ask for the account number. I use VBPD's **1004808**.
- Tell them you need to get Crawford County Sheriffs Office ITI installed on a workstation.
- They may ask the name of the old PC so make sure you have it.
- From there they should log in and take care of it for you.

**FYI:** there are **two instances for CCSO**: the normal county instance and the 911/Warrants instance. Make sure you are clear with support on which one you need to be installed.

---

## 🆕 New Guide: CCSO Installation (Version-Specific)

- **Download link:** [https://downloads.omnigo.one/iti/2023.3.1.17549/](https://downloads.omnigo.one/iti/2023.3.1.17549/)
- **Server Address:** `app7.omnigo.com`
- **Port Number:** `12121`
- **Licensing:** See the list at the bottom of this page.

---

### Important Notes for Download/Version

**You need the version that the server is running:**

- **VBPD's Version:** `2023.3.1.17549`
- **CCSD's Version:** `2025.1.1.18988`

---

### Additional Info: Separate Instances (Multi-Client Configuration)

If you need a separate instance of Omnigo, such as CCSD accessing VBPD, and vice versa, follow these steps:

1.  Make a new folder in `Program Files (x86)`. Name it something that makes sense (e.g., `ITIPS - CCSD` or `ITIPS - VBPD`).
2.  Copy Files from `ITIPS` to your new folder.
3.  Edit Folder Permissions for your new folder to allow **Full Control for Users**.
4.  Find the config file at: `"C:\Program Files (x86)\ITIPS\<Version>\ITIPS.exe.config"`
5.  Change the following values in the `ITIPS.exe.config` to match the Server Info indicated below:
    ```xml
    <add key="data.comserver.address" value="VBPD-DATA" />
    <add key="data.comserver.port" value="5002" />
    ```
    _Only edit the text after `value=` between the quotation marks (e.g., `"VBPD-DATA"` and `"5002"` in this example)._
6.  Move back up to the previous folder (The folder that contains `appstart.exe`).
7.  Open `AppStart.exe.config`.
8.  Change the following value:
    `<appFolderName>C:\Program Files (x86)\ITIPS\2023.3.1.17549</appFolderName>`
    _Edit the path to reflect the new folder you created in step 1 (i.e., `C:\Program Files (x86)/ITIPS - CCSD\2023.3.1.17549`)._
9.  At this point Omnigo should load.
10. You may get an error that lets you know that the workstation is not authorized. See the licensing section below.
11. Whomever is doing the licensing will need the **hostname** of the workstation in order to add it to the allow list.

- **VBPD's Server Info:** `VBPD-DATA // Port: 5002`
- **CCSD's Server Info:** `app7.omnigo.com // Port: 12121`

- **Licensing Contacts:**
  - CCSD Licensing: Linda, or Omnigo at **866.448.4872**
  - VBPD Licensing: Omnigo at **866.448.4872**
  
- **Account Numbers:**
  - CCSD Acct \#: **1004377**
  - VBPD Acct \#: **1004808**

---

## 📄 Latest Licensing and Workstation Authorization Info

- **Download link for the program is here:** [https://downloads.omnigo.one/iti/2023.3.1.17549/](https://downloads.omnigo.one/iti/2023.3.1.17549/)
- **Server Address (for install):** `app7.omnigo.com`
- **Port Number (for install):** `12121`
- **For licensing, see the list at the bottom of this page.**

### Version Notes

**You need the version that the server is running:**

- **VBPD's Version:** `2023.3.1.17549`
- **CCSD's Version:** `2025.1.1.18988` (As of 2025-09-12)

### Separate Instances (VBPD/CCSD) Configuration

If you need a separate instance of Omnigo, such as CCSD accessing VBPD, and vice versa, follow these steps:

1.  Make a new folder in `Program Files (x86)`. Name it something that makes sense (e.g., `ITIPS - CCSD` or `ITIPS - VBPD`).
2.  Copy Files from `ITIPS` to your new folder.
3.  Edit Folder Permissions for your new folder to allow **Full Control for Users**.
4.  Find the config file at: `"C:\Program Files (x86)\ITIPS\<Version>\ITIPS.exe.config"`
5.  Change the following values in the `ITIPS.exe.config` to reflect the Server Info listed below:
    ```xml
    <add key="data.comserver.address" value="VBPD-DATA" />
    <add key="data.comserver.port" value="5002" />
    ```
    _Only edit the text after `value=` between the quotation marks (e.g., `"VBPD-DATA"` and `"5002"` in this example)._
6.  Move back up to the previous folder (The folder that contains `appstart.exe`).
7.  Open `AppStart.exe.config`.
8.  Change the following value:
    `<appFolderName>C:\Program Files (x86)\ITIPS\2023.3.1.17549</appFolderName>`
    _Edit the path to reflect the new folder you created in step 1 (i.e., `C:\Program Files (x86)/ITIPS - CCSD\2023.3.1.17549`)._
9.  At this point Omnigo should load.
10. You may get an error that lets you know that the workstation is not authorized. See the licensing section below.
11. Whomever is doing the licensing will need the **hostname** of the workstation in order to add it to the allow list.

- **VBPD's Server Info:** `vbpd-data.vanburencity.org // 5002`
- **CCSD's Server Info:** `app7.omnigo.com // 12121`

### Licensing Contacts & Account Numbers

- **CCSD Licensing:** Linda, or Omnigo at **866.448.4872**
- **VBPD Licensing:** Omnigo at **866.448.4872**
- **CCSD Acct \#:** **1004377**
- **VBPD Acct \#:** **1004808**

### Workstation Authorization

- **UPDATE:** These users now have access to add/remove authorized workstations.
- Please follow the instructions on the attached document: `How_to_add_or_remove_workstation_licenses.pdf`
- **Users that have administrative access to Authorize Workstations:**
  - Brady Wiley
  - Doug Smith
  - Litzy Martinez
  - Tonya Luansiotha
  - Gina Harris
  - Brandon Chancey
