---
tags:
  - guide
  - ks-computing
  - software-development
  - powershell
---

The dev team believes that every member brings unique skillsets, and automation should be accessible to anyone interested in learning it. Programming is a powerful tool for codifying our workflows—and we hope this guide makes it easier for everyone to contribute to that effort.

**Don't worry if this seems complex - you're not expected to understand everything immediately. This guide will walk you through step by step, and you can always ask for help!**

## Our Setup

We use Gitea as our source control solution, our server is self hosted here: http://gitea.kscomputing.local:3000/

Credentials to access it can be found in IT Glue.

**Understanding Gitea:** When you visit this link, you'll see a file list - these are all our scripts and tools. Click on the filename itself (not the commit message next to it). Look for files ending in `.ps1` - those are PowerShell scripts you can download and use.

We usually use IT Glue to store most API keys and tokens.

## Main Technologies We Use

### Web Development

- **WordPress** - the main site is a wordpress site, but the internal dev team has not touched it at this point
- **PHP** - there is 1 project which Stabiliservers paid for to sync between Stabiliservers WHMCS and Autotask, however the teams knowledge of PHP and the fact that WHMCS isn't open sourced, made understanding and resolving the issue extremely difficult, the project was tabled
- **Node.js** - all API/Server side code we write is written in Node.js and the MERN Stack (we actually use PostgreSQL, not Mongo)
- **React** - any custom front ends we write are written in React + Vite
- **Express** - The API framework we love is Express
- **VSCode** - This is the preferred IDE for software development and scripting
- **Git** - we use this for version control, it is the client that you install on your computer

### Scripting

- **Batch** - most of the legacy scripts we are replacing are written in batch (not bash)
- **PowerShell** - This is the standard scripting choice at K&S, as the majority of our clients are Windows clients.

## Understanding PowerShell Script Parameters (Settings/Options)

PowerShell scripts themselves can accept different arguments (we call these "parameters" or "settings"), this just allows us to call the scripts and pass in different values to do different things. For instance, if you wanted to write a script to send an email to a list of customers, you wouldn't write a script for each customer because if the message changed you'd have to go and update hundreds of scripts. It's easier to write a script that accepts the customer's email address and the message as arguments, and allows you to use the same code in different ways, depending on how you need to call it.

Let's say we have this script which sends emails to different people:

```powershell
# Send-Email.ps1

param (
    [Parameter(Mandatory=$true)]
    [string]$EmailAddress
)

Write-Host "Simulating sending an email to: $EmailAddress"
# In a real script, your email sending logic (e.g., using Send-MailMessage) would go here.
Write-Host "Email sent successfully! ✅"
```

What this script does:

- The `param` block defines the parameters (the settings or options) the script can accept.
- `[Parameter(Mandatory=$true)]` makes the `-EmailAddress` parameter required. This means you can't call the function without giving it an email.
- `[string]$EmailAddress` declares a variable named `$EmailAddress` that will store the argument you pass.
- `Write-Host` simply prints a message to the console, simulating the action.

Because this script is written to accept parameters, we can call it like this:

```
.\Send-Email.ps1 -EmailAddress "example.user@email.com"
```

This is important to note, especially when running a script you didn't write, or when running a script that an LLM wrote for you, the first step is understanding what parameters are accepted.

## Running One of Our Scripts

The general flow of intake to delivery should go:

1. Rodney assigns ticket
2. Tech takes ticket, investigates if there are any existing scripts for the solution either in Ninja or in our commands/scripts repo here: http://gitea.kscomputing.local:3000/KS_Dev_Team/Commands_and_Scripts

If a solution is there, click on the file from the list, then at the top right of the page you'll find a download button. If you hover it should say "download file". Download the file, right click the file, and click "copy as path".

### Opening PowerShell as Admin

Next, you need to launch PowerShell as an administrator:

1. Right-click the Start button
2. Select "Windows PowerShell (Admin)" or "Terminal (Admin)"
3. You'll know it's admin because the title bar will be blue (instead of black) and say "Administrator"

### Navigating to Your Downloaded Script

In the PowerShell window, type `cd` (remember the space after) and then paste the path, and backspace until the filename is gone. Your final command should look something like:

```
cd "Z:\profiles\roger\Downloads\"
```

**Note:** If you don't see `.ps1` at the end of filenames in File Explorer, go to File Explorer → View → File name extensions (check the box).

If you type `dir` and press enter you should see the script file listed, this is how you can confirm that you are in the right directory to run the script.

### QUICK COMMANDS REFERENCE

```
cd "path"           → go to folder
dir                → list files  
pwd                → where am I?
Get-Help cmdlet    → how do I use this command?
```

### Setting Execution Policy

Sometimes at this point you'll need to set the execution policy to allow running scripts, this is a group policy determined security setting, and will vary per client so this may or may not be required, but running it even when not required won't hurt anything, so it's generally a good idea to run this now:

```
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope CurrentUser
```

### Testing Your Scripts (Baby Steps Approach)

Always start small and work your way up:

```powershell
# Step 1: Test the script with -WhatIf first (shows what would happen, but doesn't do it)
.\YourScript.ps1 -WhatIf -Verbose

# Step 2: Try on ONE test item with confirmation prompts
.\YourScript.ps1 -ComputerName "TestPC" -Confirm

# Step 3: Finally run for real after you're confident
.\YourScript.ps1 -ComputerName "ProductionPC"
```

Now you can run the script, remember to pass any required parameters along as well.

Monitor the output.

## Common Troubleshooting

**Don't panic if you see red text!** PowerShell errors usually tell you exactly what's wrong. Here are the most common issues:

- **"The file cannot be loaded because running scripts is disabled"** → Run the execution policy command above
- **"File not found"** → You're probably in the wrong directory. Use `pwd` to check where you are, then `cd` to the right folder
- **"Parameter X is required"** → The script needs additional settings. Look at the script file or ask for help
- **Red error text** → Read the message carefully - it usually tells you exactly what went wrong

## Writing Your Own Script

With the emergence of LLMs, it's never been easier to write your own script. Here are some tips from our internal K&S Dev team:

### Which LLM you use matters

Claude and Gemini are generally much better at writing PowerShell than ChatGPT is, with Claude being generally recognized as the best.

### Context matters - Use This Template

When writing a prompt to generate a script, use this template to give the LLM everything it needs:

```
I need a PowerShell script that:
- Does: [specific task - be very detailed]
- Takes these inputs/settings: [what parameters you want to pass in]
- Should handle errors by: [logging to file, stopping completely, continuing with next item]
- Runs on: [Windows 10/11, Server 2019, etc.]
- Needs to work with: [specific software, API, or system]

Example of what I want to happen:
[step-by-step walkthrough of the process]

The script should accept these parameters:
- [list each setting/option the script should accept]

When the script finishes, it should:
- [what output or confirmation you want to see]
```

**Real-world examples of good automation candidates:**

- Reset user password in Active Directory for multiple users
- Get disk space report from a list of remote computers
- Export email addresses from a specific Outlook folder
- Check Windows Update status across multiple servers

When you're finished, copy the result into another LLM and ask it for a code review. A good flow for this is: **Claude → Gemini**

If Gemini has any feedback that seems valid, try to research and see if there is cause for concern, but if there is, paste the feedback back into Claude, and ask it to implement the feedback.

Via this pipeline you can use one LLM to write the code, and another to review. Once they both agree that the code should function as expected, you're ready to test.

## ⚠️ Safety First

**GOLDEN RULE: If you're nervous about running a script, you should be nervous.** Trust your gut - if something feels risky, ask for help first.

**Before running ANY script on production:**

1. Read through it - do you understand what it's doing?
2. Look for scary words like: Remove, Delete, Clear, Drop, Truncate, Uninstall
3. When in doubt, ask in Teams: "Hey, does this look safe?"

**MAKE SURE THAT YOU AREN'T PERFORMING ANY DESTRUCTIVE ACTIONS** such as:

- Deleting anything
- Performing any action that could result in customer data loss
- Submitting any API call that is calling a DELETE/Update

If you are unsure, feed your code to an LLM and ask it the following (put the prompt before the code):

`Act as an expert security and code review AI. Your sole task is to analyze the code below for any dangerous operations and provide a simple, two-part verdict. Specifically, look for any code that modifies the file system (deletes, specifically performing destructive actions), executes destructive database queries like DELETE or UPDATE, makes data-altering API requests using methods like POST, PUT, or DELETE, or runs raw system commands. Your entire response must be formatted as follows: the first line must be either "**Verdict: Safe.**" or "**Verdict: Caution Advised.**" If, and only if, the verdict is "Caution Advised," add a second line with a single, concise sentence explaining the primary reason. Provide no other explanation or analysis. This is for an MSP, we may need to perform destructive actions, but we want to make sure we are aware of them before doing so Analyze this code:`

### What If It Breaks?

**Don't worry!** Most PowerShell scripts can't permanently damage a computer. Here's what you should know:

- **Worst case scenario:** Restart the computer and log back in - this fixes most issues
- **Always have:** The customer's contact information handy before you start
- **Know who to call:** Have the K&S dev team contact ready if you get stuck
- **Script acting weird?** Press Ctrl+C to stop it immediately

**IF YOU ARE performing a destructive action**, you should take steps to mitigate exposure:

Destructive actions are sometimes necessary to solve a problem, but they carry significant risk. An accidental deletion or incorrect update can lead to customer data loss and significant downtime. Before running any script that modifies or deletes data, you **must** implement the following safety measures to minimize risk and ensure the action is controlled, reversible, and logged.

- If you are deleting a customer's Outlook profile, you should `.old` the file and just make a new one, leaving the old one intact.
- If you're deleting something via an API call, you need to be testing via a test environment before submitting against the actual customer data, to be 100% sure.

### Implement `-WhatIf` and `-Confirm` Switches

Many PowerShell cmdlets that perform destructive actions come with built-in safety features. The two most important are `-WhatIf` and `-Confirm`. Always use these during testing.

- `-WhatIf`: This switch shows you **what the command would do** without actually doing it. It's a dry run that is 100% safe.
    
- `-Confirm`: This switch will prompt you for approval **before it performs each action**, forcing you to consciously approve every deletion or change.
    

When writing your own functions, you can add this same functionality by adding `[CmdletBinding(SupportsShouldProcess = $true)]` to the top of your script or function.

**Example:** Before running `Remove-Item -Path "C:\Some\Important\File.dat" -Recurse`, you should first run:

```powershell
# See what would be deleted without actually deleting it
Remove-Item -Path "C:\Some\Important\File.dat" -Recurse -WhatIf

# If the -WhatIf output looks correct, run it with -Confirm
# This will ask you "Are you sure?" for every item.
Remove-Item -Path "C:\Some\Important\File.dat" -Recurse -Confirm
```

### Favor Renaming and Moving Over Deleting

The single best way to make a destructive action safer is to make it reversible. Instead of permanently deleting a file or registry key, rename it or move it to a temporary location. This gives you an immediate "undo" button.

- **For Files/Folders:** Instead of deleting a user's profile folder, rename it. This preserves the data in case you need to recover it.
    
    - **Bad:** `Remove-Item -Path "C:\Users\jdoe"`
        
    - **Good:** `Rename-Item -Path "C:\Users\jdoe" -NewName "C:\Users\jdoe.old"`
        
- **For API Calls:** Check if the API supports "soft deletes" where an item is marked as deleted but can be recovered for a period of time. Always favor this over a permanent, irreversible deletion.
    

### Always Have a Rollback Plan

Before you run the script, ask yourself one critical question: "**How do I undo this if it goes wrong?**" Your rollback plan is your emergency escape hatch.

- **Simple Rollback:** Your plan might be as simple as the renaming strategy above—e.g., "If the script fails, I will delete the new profile and rename the `.old` folder back to its original name."
    
- **Backup Verification:** For larger-scale actions (like modifying a database or a critical file server), the plan must include verifying that a **recent, tested backup** exists. Confirm the backup _before_ you run the script.
    
- **Document the Plan:** Write down the rollback steps. In a stressful situation, having a clear checklist is invaluable.
    

### Test in an Isolated Environment First

Never test a destructive script on live customer data. You must have a safe, isolated environment to verify its behavior.

- **Create a Sandbox:** Create a test folder, a dummy user account, or a temporary virtual machine that mimics the production environment. Run your script there first to ensure it only affects the intended targets.
    
- **Use Test/Dev Accounts:** When working with an API, use credentials for a development or test tenant (like a Microsoft 365 developer tenant). This ensures your tests don't accidentally modify real customer data. Your goal is to be 100% confident in the script's behavior _before_ it ever touches a production system.
    

### Incorporate Clear Logging

If something goes wrong, you'll need to know exactly what the script did. Good logging is not optional; it's a requirement for responsible automation.

- **Use Transcripts:** The easiest way to log everything is with PowerShell's transcript feature. It records every command run and all console output to a text file.
    
- **Be Verbose:** Use the `Write-Verbose` command throughout your script to output key information, like which file is being processed or what API call is being made. Users can see this extra detail by running your script with the `-Verbose` switch.
    

**Example of using a transcript:**

```powershell
# Place this at the very beginning of your script
$LogPath = "C:\Logs"
$LogFile = Join-Path -Path $LogPath -ChildPath "MyScriptLog-$(Get-Date -Format 'yyyy-MM-dd-HH-mm-ss').txt"
Start-Transcript -Path $LogFile

# --- Your script logic goes here ---
Write-Verbose "About to rename the user profile..."
Rename-Item -Path "C:\Users\jdoe" -NewName "C:\Users\jdoe.old" -Verbose
Write-Host "Script finished."
# --- End of your script logic ---

# Place this at the very end to stop logging
Stop-Transcript
```

# Handling Secrets, Passwords, and API Keys

One of the most critical aspects of scripting and automation is handling sensitive information securely. A leaked API key or password can lead to a major security breach. Our policies are simple but strict and cover two primary risk areas: how secrets are stored in code and how they are handled when using external services.

1. **Hard-Coding:** You must **NEVER** hard-code secrets (passwords, tokens, API keys) directly into your script files. If that script is ever checked into Git, emailed, or left on a customer's machine, the secret is compromised.
    
2. **Third-Party Services:** You must **NEVER** paste secrets or code containing secrets into public Large Language Models (LLMs) like ChatGPT, Claude, or Gemini. These services are not private and can expose our data.
    

This guide outlines the official K&S procedures for managing secrets securely.

## The K&S Standard: PowerShell SecretManagement

To prevent hard-coding, we use PowerShell's modern, built-in modules designed specifically for this purpose. The solution is a combination of two modules:

- **`Microsoft.PowerShell.SecretManagement`**: This module is like a universal remote for secrets. It provides the standard commands (`Get-Secret`, `Set-Secret`) but doesn't actually store anything itself.
    
- **`Microsoft.PowerShell.SecretStore`**: This is the **vault**. It's a secure, encrypted file stored locally on your user profile. The `SecretManagement` module talks to this vault to save and retrieve your secrets.
    

Think of it like a password manager's browser extension. The extension (`SecretManagement`) fills in the password, but the actual encrypted database is the vault (`SecretStore`).

### First-Time Setup (Do This Once)

You'll need to set up your local vault on your workstation one time. Open an administrative PowerShell prompt and run the following commands.

```powershell
# Install the necessary modules from the PowerShell Gallery
Install-Module Microsoft.PowerShell.SecretManagement
Install-Module Microsoft.PowerShell.SecretStore

# Register SecretStore as your default vault
Register-SecretVault -Name LocalStore -ModuleName Microsoft.PowerShell.SecretStore -DefaultVault
```

The first time you store a secret, you will be prompted to create a password for your vault. **This password protects all your local secrets, so make it strong and save it in your personal IT Glue vault.** You will need this password to "unlock" your vault once per PowerShell session.

### Official Workflow for Using Secrets in Scripts

Follow this process every time you need to use a credential in a script.

1. **Source of Truth is IT Glue:** All API keys, service account passwords, and other secrets are officially stored in **IT Glue**. This is our master record.
    
2. **Retrieve from IT Glue:** When you need to automate a task, retrieve the necessary secret from the relevant entry in IT Glue.
    
3. **Store it in Your Local Vault:** Add the secret from IT Glue to your local `SecretStore` vault. Give it a logical, memorable name. This is a one-time action for that secret on your machine.
    
    ```powershell
    # The command will securely prompt you to paste the secret value
    Set-Secret -Name "ClientX_RMM_API_Key" -Vault LocalStore
    ```
    
4. **Use the Secret in Your Script:** Now, your script can securely retrieve the secret by name without ever exposing it in the code.
    
    ```powershell
    # This script is safe to check into Git because the secret isn't in the file.
    
    # Retrieve the API key from the local vault
    $apiKey = Get-Secret -Name "ClientX_RMM_API_Key" -AsPlainText
    
    # Use the key in an API call
    $headers = @{
        "Authorization" = "Bearer $apiKey"
    }
    Invoke-RestMethod -Uri "https://api.clientx.com/v1/devices" -Headers $headers
    ```
    

## A Critical Exception: Securely Using LLMs

When writing or reviewing code, the safest place to work with scripts that contain sensitive information is our private, self-hosted LLM.

### The Solution: Our Private LLM

We have an internal LLM environment that is completely secure and isolated within the K&S network. It uses OpenWebUI as the chat interface and the Ollama system on the backend. Anything you paste here **never leaves our network**.

- **Access Link:** **[http://192.168.60.145:3000/](http://192.168.60.145:3000/)**
    
- **Requirement:** You **must be connected to the K&S network** (in-office or via VPN). Contact the dev team if you need an account.
    

### When to Use Which LLM

Use this simple guideline to decide which tool is appropriate.

- ✅ **Use the K&S Private LLM when...**
    
    - ...your code or prompt contains **any** sensitive data. This includes API keys, passwords, server names, IP addresses, customer names, or proprietary business logic.
- ☑️ **Use Public LLMs (Claude, Gemini) when...**
    
    - ...your question is completely generic and contains zero sensitive or customer-specific information (e.g., "How do I loop through an array in PowerShell?").

## Policies for Sharing and Accidental Exposure

### Accidental Exposure: Recycle Any Exposed Secret

If you accidentally paste a secret into a public LLM, you **must consider it immediately and permanently compromised.** The only acceptable response is to "recycle" or "rotate" that secret:

1. **Immediately** generate a new secret (e.g., a new API key).
    
2. Update every application and script where the old secret was being used.
    
3. Decommission and delete the old, compromised secret.
    

Leaks are a real threat. In mid-2024, links to OpenAI's unreleased GPT-5 documentation were discovered after being indexed by Google, proving that even data intended to be private within these large tech companies can surface publicly.

### Intentional Sharing with Colleagues

**Do not use email or Teams to send passwords or API keys.** If you need to share a secret with another technician (e.g., for them to add to IT Glue), use our secure sharing tool: **[https://secureshare.kscomputing.com/](https://secureshare.kscomputing.com/)**

When sharing, **always set an expiration** and a **password** on the share. Send the link through one channel (like Teams) and the password through a separate one (like a text message or phone call). This tool is for temporary transfers, not long-term storage.

---

## Related

- [[software-development/algorithms|Algorithms]]
- [[software-development/dependency-injection|Dependency Injection]]
- [[software-development/mern-postgresql-mastery|MERN + PostgreSQL Mastery]]
- [[software-development/pointers-c|Pointers (C)]]
- [[software-development/rust|RUST]]
- [[software-development/typescript-mastery|TypeScript Mastery]]
- [[personal/my-systematic-learning-engine|My Systematic Learning Engine]]
- [[ks-computing/k-and-s-computing-development-guide|K&S Computing Development Guide]]
- [[ks-computing/lifebreathe-dev-quickstart|Lifebreathe Dev Quickstart]]