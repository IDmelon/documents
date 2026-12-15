---
title: "Deploying Workflow Automation"
description: ""
lead: ""
date: 2026-06-17T11:07:06+03:30
lastmod: 2026-12-08T11:07:06+03:30
draft: false
images: []
type: docs
weight: 321130
---

This guide explains how to deploy a workflow to multiple devices at scale. Once a workflow is created and tested in the `Workflow Editor`, you can roll it out across many machines using **Microsoft Intune**, **PowerShell Remoting**, or **PsExec**.

> **Tip:** For a handful of computers on your network, you do not need a script. The **Network computers** tab of the Workflow Editor's **Register workflow** window copies and registers the workflow on the computers you choose, over PowerShell Remoting. See [Registering on network computers](../workflow_automation/#registering-on-network-computers).

Deployment always involves two things on each target device:

1. **The exported workflow file** — a `.json` workflow exported from the Workflow Editor (see [Export a Workflow](../workflow_automation/#export-a-workflow)).
2. **The registration** — the `automationcli` command that registers the workflow with the Workflow Runner so it runs on its trigger condition (see [Registering workflows with automationcli](../workflow_automation/#registering-workflows-with-automationcli)). For the **Security key presence (card tap)**, **Transparent unlock**, and **Transparent lock** triggers, the same command with `--accesskey` also sets the workflow in Accesskey.

> **Prerequisite:** Workflow Automation, with its **Workflow Runner** component, must be installed on every target device. For the **Security key presence (card tap)**, **Transparent unlock**, and **Transparent lock** triggers, IDmelon Accesskey (**version 3.12.1 or later**) must be installed as well. With Intune you can deploy these apps the same way you deploy any other application; see [Automatic Software Deployment](../../../for_administrators/automatic_software_deployment/deploy_with_intune/) for guidance on packaging and assigning apps, and [Silent installation](#silent-installation) for the setup's command-line options.

<!-- -->

> **Note:** If a target device runs only signed workflows (its signature policy is **Require**), export the workflow with a signing certificate set up, and make the device trust that certificate before you register the workflow. See [Signed workflows](#signed-workflows).

<!-- -->

> **Note:** The scripts in this guide are examples and will need to be adjusted to your environment. Update them based on:
>
> - The **file name** and **path** of the exported workflow (`documentation_sample.json` is only a placeholder).
> - Whether the workflow `.json` file **already exists** on the device and you only want to update its contents, versus copying it for the first time.
> - Whether you want to **change the file name or path** of the workflow, in which case remove the old registration and register the new location.
> - The source location you copy the workflow from.

## Silent installation

The Workflow Automation setup (`Setup.exe`) installs silently with `/S`. Add these options to choose its components. Each one is `=1` (install) or `=0` (don't install); `keep` keeps what is installed now.

| Option                  | Component                                                                                           |
| ----------------------- | --------------------------------------------------------------------------------------------------- |
| `/EDITOR=1\|0\|keep`    | **Workflow Editor**, together with the Chained Workflows Designer.                                  |
| `/RUNNER=1\|0\|keep`    | **Workflow Runner**, the service that runs the registered workflows.                                |
| `/SHORTCUTS=1\|0\|keep` | **Desktop shortcuts** of the Workflow Editor and the Chained Workflows Designer.                    |
| `/JAVABRIDGE=1\|0`      | **Java application support** (Java Access Bridge). Without it, Java support is left as it is.       |
| `/BRIDGE=1\|0`          | **IDmelon VDI Bridge**, for capturing and running workflows in VDI sessions opened from the device. |
| `/SESSION=1\|0`         | **IDmelon VDI Session**, for VDI session hosts and images.                                          |

Without any option, a new installation gets the Workflow Editor, the Workflow Runner, and the desktop shortcuts, and an update keeps what was installed. `automationcli` is always installed.

For example, to install only the Workflow Runner, with Java support, on devices that only run workflows:

```bash
Setup.exe /S /EDITOR=0 /RUNNER=1 /SHORTCUTS=0 /JAVABRIDGE=1
```

> **Note:** Java support is no longer turned on by default. If the workflows automate Java applications, add `/JAVABRIDGE=1`. The `/EnableJava=1` option of earlier versions still works.
>
> **Note:** A silent install that selects neither the Workflow Editor nor the Workflow Runner stops with exit code `2`.

## Signed workflows

If a device's signature policy is **Require**, its Workflow Runner registers and runs only workflows signed by a certificate the device trusts. Under the default policy, **Warn**, unsigned workflows still run, with a warning in the log. See [Workflow signing](../workflow_automation/#workflow-signing).

To deploy to such devices:

1. On the computer where you build the workflows, set up a signing certificate in the Workflow Editor, and export the workflow. The exported `.json` file is signed.
2. Export the public part of the certificate as a `.cer` file (**Export for other computers (.cer)...**).
3. On each device, trust the certificate before you register the workflow, and set the policy if you have not done so with Group Policy:

   ```bash
   automationcli signing trust --cert "C:\ProgramData\IDmelon\Workflow Automation\Deployment\workflow_author.cer"
   automationcli signing policy --set require
   ```

   Both commands must run as an administrator (or as System). `signing trust` reports **Already trusted** when the certificate is already trusted, so it is safe to run again.

> **Note:** Any change made to a signed workflow file after signing (for example, editing it by hand) makes the file invalid, and it does not run under any policy except **Off**. Change the workflow in the Workflow Editor and export it again instead.

## Deploying in a Kiosk Environment

In a kiosk environment, deployment is the most important part of the rollout, because the `Workflow Editor` itself cannot run in kiosk mode (Windows allows only one application at a time in kiosk mode; see [Workflow Automation in Kiosk Environment](../configuring_for_kiosk_env/)).

The recommended approach is:

1. **Train the workflow on a normal user.** Build and test the workflow in a standard Windows account on a representative device, then export it as a `.json` file.
2. **Use Intune to register the workflow on every kiosk device.** Distribute the exported workflow file and register it across all kiosk machines with an Intune platform script.

Kiosk devices only run workflows, so they need only the Workflow Runner. Install Workflow Automation on them with `/S /EDITOR=0 /RUNNER=1 /SHORTCUTS=0` (see [Silent installation](#silent-installation)).

### Step 1: Train and export the workflow on a normal user

1. On a standard Windows account (not a kiosk account), open the `Workflow Editor` and create your workflow.
2. Make sure each UI element selector is configured so it is **not dependent on your local system**, so the workflow runs reliably on other devices (see [UI element selector](../workflow_automation/#ui-element-selector)).
3. Test the workflow end to end with the **Run** button.
4. Export the workflow as a `.json` file (see [Export a Workflow](../workflow_automation/#export-a-workflow)). If the kiosk devices run only signed workflows, set up your signing certificate first (see [Signed workflows](#signed-workflows)).

![Workflow Exportation](/images/vendor/workflow_automation/automation_app/workflow_exportation.png)
> **Figure:** Exporting a workflow.

### Step 2: Distribute the workflow and register the automation command via Intune

> **Note:** The script does not copy the workflow file. Before it runs, copy the exported workflow file to `C:\ProgramData\IDmelon\Workflow Automation\Workflows` on each device, using the same file name as in the script.

You will use a PowerShell **platform script** in Intune to register the workflow on each device. The script registers the workflow only when it is not registered yet, and refreshes the runner only when the file's hash has changed.

1. Copy the exported workflow file to each device. In the example below, the workflow is expected at `C:\ProgramData\IDmelon\Workflow Automation\Workflows\documentation_sample.json`.

2. Create the deployment script, set `$accesskeyTrigger` to match the workflow's [trigger condition](../workflow_automation/#trigger-condition), and save it as a `.ps1` file:

   ```bash
   #region Configuration
   # Update whenever the workflow file changes, so Intune runs this script again
   $lastModified     = '2026-12-08T12:00:00Z'
   $workflowFileName = 'documentation_sample.json'
   $workflowDir      = 'C:\ProgramData\IDmelon\Workflow Automation\Workflows'
   $markerDir        = 'C:\ProgramData\IDmelon\Workflow Automation\Deployment'
   # Empty for the Application launch, Screen unlock/lock, User logon, and Window appear triggers.
   # For the triggers driven by Accesskey: 'onSecurityKeyPresence' (card tap), 'onTransparentUnlock', or 'onTransparentLock'
   $accesskeyTrigger = 'onSecurityKeyPresence'
   $cli              = Join-Path -Path $env:ProgramFiles -ChildPath 'IDmelon\Workflow Automation\automationcli.exe'
   #endregion

   $workflowPath = Join-Path -Path $workflowDir -ChildPath $workflowFileName
   $markerFile   = Join-Path -Path $markerDir -ChildPath "$workflowFileName.deployed"

   if (-not (Test-Path -LiteralPath $workflowPath)) {
       Write-Output "Workflow not found: $workflowPath"
       exit 1
   }

   $workflowVersion = (Get-FileHash -LiteralPath $workflowPath -Algorithm SHA256).Hash.Substring(0, 16)
   Write-Output "Workflow version: $workflowVersion"

   $list = & $cli workflows list --json
   if ($LASTEXITCODE -ne 0) {
       Write-Output "Could not list the registered workflows (exit code $LASTEXITCODE)."
       exit 1
   }
   $registered = [bool](($list -join "`n" | ConvertFrom-Json) | Where-Object { $_.path -eq $workflowPath })

   $changed  = $false
   $recorded = if (Test-Path -LiteralPath $markerFile) { Get-Content -LiteralPath $markerFile -TotalCount 1 -ErrorAction SilentlyContinue }
   if ($recorded -and $recorded.Trim() -eq $workflowVersion) {
       Write-Output "Already at version $workflowVersion."
   } else {
       try {
           New-Item -Path $markerDir -ItemType Directory -Force | Out-Null
           Set-Content -LiteralPath $markerFile -Encoding UTF8 -Value @(
               $workflowVersion
               "DeployedUtc = $((Get-Date).ToUniversalTime().ToString('o'))"
               "Target      = $workflowPath"
           )
           Write-Output "Recorded version $workflowVersion for: $workflowPath"
           $changed = $true
       } catch {
           Write-Output "Failed to write the marker file: $_"
           exit 1
       }
   }

   if (-not $registered) {
       $addArgs = @('workflows', 'add', '--path', $workflowPath)
       if ($accesskeyTrigger) { $addArgs += @('--accesskey', $accesskeyTrigger) }
       & $cli @addArgs
       if ($LASTEXITCODE -ne 0) {
           Write-Output "Registration failed (exit code $LASTEXITCODE)."
           exit 1
       }
       Write-Output "Registered: $workflowPath"
   } elseif ($changed) {
       & $cli workflows refresh
       if ($LASTEXITCODE -ne 0) {
           Write-Output "Refresh failed (exit code $LASTEXITCODE)."
           exit 1
       }
       Write-Output "Refreshed: $workflowPath"
   } else {
       Write-Output "Already registered."
   }

   exit 0
   ```

   > **Note:** The script registers the workflow for all users. To register it for a specific Windows user only, add `@('--user', 'NAME')` to `$addArgs`. To register it for all users except some, add `@('--exclude', 'NAME,NAME')` instead.
   >
   > **Note:** With `$accesskeyTrigger` set, `automationcli` also sets the workflow in Accesskey, so the script no longer calls `accesskeycli` directly. Workflows registered by earlier versions of this script, which called `accesskeycli`, are still recognized as registered.
   >
   > **Note:** If the devices run only signed workflows, trust the signing certificate before the workflow is registered, for example by adding `automationcli signing trust --cert "PATH.cer"` near the top of the script. See [Signed workflows](#signed-workflows).

3. Create a PowerShell script policy in Intune:
   - Navigate: **Devices > Windows > Scripts and remediations > Platform Scripts**.
   - Select **Add**.
   - Basics: Name the script (e.g., "Deploy Workflow Automation").
   - Select **Next**.
   - Upload script: Select your `.ps1` file.
   - Run this script using the logged-on credentials: **No** (run as System).
   - Enforce script signature check: **No**.
   - Run script in 64-bit PowerShell: **Yes** (recommended on Windows 11).
   - Assignments: Assign to the kiosk **device** groups.
   - Review + add: Confirm and create the script deployment.

> **Note:** Run the script as **System** so the workflow is registered on the device regardless of which kiosk user logs on.

![Register Automation Command Intune - 1](/images/vendor/workflow_automation/automation_app/intune_platform_script_1.png)
![Register Automation Command Intune - 2](/images/vendor/workflow_automation/automation_app/intune_platform_script_2.png)
![Register Automation Command Intune - 3](/images/vendor/workflow_automation/automation_app/intune_platform_script_3.png)
> **Figure:** Powershell script policy in intune.

<!-- -->

> **Note:** To roll out a new version of the workflow, replace the workflow file on the devices, update `$lastModified` in the deployment script, and upload the script again. Intune runs a platform script again only when its content changes. When the file's hash has changed, the script runs `automationcli workflows refresh` so the runner reloads it. Keep `$workflowFileName` and `$workflowDir` unchanged, since the registration points to that path.

### Removing the workflow

To remove the automation later, deploy a script that removes the registration:

```bash
automationcli workflows remove --path "C:\ProgramData\IDmelon\Workflow Automation\Workflows\documentation_sample.json"
```

For a workflow registered with `--accesskey`, add the same option so it is removed from Accesskey too, for example `--accesskey onSecurityKeyPresence`. To also delete the workflow file, delete it after the registration is removed.

For a workflow set in Accesskey directly with `accesskeycli`, use:

```bash
accesskeycli workflow-automation -r --trigger-condition onSecurityKeyPresence
```

For the **Transparent unlock** or **Transparent lock** trigger, use `onTransparentUnlock` or `onTransparentLock` instead. Add `-x NAME` to remove only the workflow set for that Windows user.

> **Warning:** Without `--trigger-condition`, the command removes every workflow set in Accesskey, for all triggers and users.

## Deploying with PowerShell Remoting

PowerShell Remoting lets you push the workflow and register it on remote devices over WinRM. This is useful for ad-hoc rollouts or for environments without an MDM.

> **Tip:** Once steps 1 and 2 below work for a device, you can register workflows on it from the Workflow Editor instead of with step 3: use the **Network computers** tab of the **Register workflow** window (see [Registering on network computers](../workflow_automation/#registering-on-network-computers)). The editor uses your own Windows account and WinRM over HTTP (port 5985), so it needs the `TrustedHosts` entry of step 1 for devices reached by IP address or outside the domain, but no `-Credential`: it always signs in with your own account. On a device outside the domain, your account must therefore exist there as an administrator, and a local account other than the built-in Administrator also needs `LocalAccountTokenFilterPolicy` set to 1 on that device.

The Workflow Automation app itself can be installed either **from Intune** (see the prerequisite above) or **over the same remoting session** by copying the installer and running it silently, as shown in the optional step below.

> **Prerequisite:** PowerShell Remoting must be enabled on the target devices (`Enable-PSRemoting -Force`), and you need administrative credentials and network connectivity to the targets.

1. Connect to the target device.

   When the target is reached **by IP address or is not domain-joined**, add it to `TrustedHosts` and authenticate explicitly:

   ```bash
   $ComputerName = "192.168.1.80"

   # Required for IP / workgroup (non-domain) targets
   Set-Item WSMan:\localhost\Client\TrustedHosts -Value $ComputerName -Concatenate

   $Session = New-PSSession -ComputerName $ComputerName -Credential (Get-Credential) -Authentication Negotiate
   ```

   > For domain-joined devices reachable by host name, `New-PSSession -ComputerName $ComputerName` is usually enough (Kerberos handles authentication), and the `TrustedHosts` step is not needed.

2. (Optional) Install the Workflow Automation app over the session.

   Skip this step if the app is already deployed through Intune.

   ```bash
   $SetupSource = "C:\Users\you\Downloads\Workflow Automation\Setup.exe"
   $SetupDest   = "C:\Temp\Setup.exe"

   Invoke-Command -Session $Session -ScriptBlock { New-Item -Path "C:\Temp" -ItemType Directory -Force | Out-Null }
   Copy-Item -Path $SetupSource -Destination $SetupDest -ToSession $Session

   # Install silently and wait for it to finish
   Invoke-Command -Session $Session -ScriptBlock { Start-Process $using:SetupDest -ArgumentList "/S" -Wait }
   ```

   > `/S` installs the default components (Workflow Editor, Workflow Runner, and desktop shortcuts). Add options to change them, for example `-ArgumentList "/S /EDITOR=0 /SHORTCUTS=0 /JAVABRIDGE=1"` for a device that only runs workflows and automates Java applications. See [Silent installation](#silent-installation).

   ![Installing Workflow Automation - client](/images/vendor/workflow_automation/automation_app/psr_installation_client.png)
   > **Figure:** Installing workflow automation using powershell remoting - client side.

   ![Installing Workflow Automation - 1](/images/vendor/workflow_automation/automation_app/psr_installation_1.png)
   ![Installing Workflow Automation - 2](/images/vendor/workflow_automation/automation_app/psr_installation_2.png)
   ![Installing Workflow Automation - 3](/images/vendor/workflow_automation/automation_app/psr_installation_3.png)
   > **Figure:** Installing workflow automation using powershell remoting - server side.

3. Copy the workflow file and register it:

   ```bash
   $WorkflowSource = "C:\ProgramData\IDmelon\Workflow Automation\Workflows\documentation_sample.json"
   $WorkflowDest   = "C:\ProgramData\IDmelon\Workflow Automation\Workflows\documentation_sample.json"

   # Ensure the destination folder exists on the remote device, then copy the workflow file
   Invoke-Command -Session $Session -ScriptBlock { New-Item -Path "C:\ProgramData\IDmelon\Workflow Automation\Workflows" -ItemType Directory -Force | Out-Null }
   Copy-Item -Path $WorkflowSource -Destination $WorkflowDest -ToSession $Session

   Invoke-Command -Session $Session -ScriptBlock {
       accesskeycli workflow-automation -s -t automation-app --action execute --workflow-path $using:WorkflowDest
   }

   Remove-PSSession $Session
   ```

   > The command above is for the **Security key presence (card tap)** trigger. You can use `automationcli workflows add --path $using:WorkflowDest --accesskey onSecurityKeyPresence` instead, which works the same way. For the **Application launch**, **Screen unlock**, **Screen lock**, **User logon**, and **Window appear** triggers, use `automationcli workflows add --path $using:WorkflowDest`. If step 2 installed the app over the same session, `automationcli` is not on that session's path yet: call it as `& "$env:ProgramFiles\IDmelon\Workflow Automation\automationcli.exe"`, or open a new session after installing.

> **Note:** Inside `Invoke-Command -ScriptBlock { ... }`, local variables are not available on the remote device. Use the `$using:` prefix (for example, `$using:WorkflowDest`) to pass a local value into the remote session.
>
> **Note:** If the device runs only signed workflows, copy the signing certificate (`.cer`) to it as well, and run `automationcli signing trust --cert "PATH.cer"` in the session before registering the workflow. See [Signed workflows](#signed-workflows).

![Register Automation Command PSR - server](/images/vendor/workflow_automation/automation_app/PRS_server.png)
> **Figure:** Registering the workflow - server side.

![Register Automation Command PSR - client](/images/vendor/workflow_automation/automation_app/PRS_result_client.png)
   > **Figure:** Registering the workflow - result on client side.

## Verifying the Deployment

After deployment, confirm that the automation runs on each device:

1. Run `automationcli workflows list` on the device and check that the workflow is listed with the expected users and trigger condition.
2. Fire the workflow's trigger on the device, for example tap a registered badge on the reader for the **Security key presence (card tap)** trigger.
3. The Workflow Runner should execute the deployed workflow automatically, showing the **Workflow is running** message in the notification area (see [While a workflow is running](../workflow_automation/#while-a-workflow-is-running)).

> **Note:** If the workflow does not run, verify that the Workflow Runner (and, for the Accesskey-driven triggers, Accesskey) is installed, that the workflow file exists at the registered path, and that the UI element selectors are not dependent on the machine where the workflow was trained. If the device runs only signed workflows, run `automationcli signing verify --path "PATH.json"` to see whether the device accepts the workflow.

For troubleshooting, check the Workflow Automation log files on the target device:

```shell
C:\ProgramData\IDmelon\Workflow Automation\Logs
```
