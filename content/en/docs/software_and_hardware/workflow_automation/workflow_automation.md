---
title: "Workflow Automation"
description: ""
lead: ""
date: 2025-12-14T11:07:06+03:30
lastmod: 2026-12-08T11:07:06+03:30
draft: false
images: []
type: docs
weight: 321110
---

## Workflow Editor

The Workflow Editor is the central environment for creating, managing, testing, and executing workflows. Within the `Workflow Editor` app, you can design and refine workflows, then export them as JSON files for use with the Workflow Runner.

![Workflow Editor](/images/vendor/workflow_automation/automation_app/workflow_editor.png)
> **Figure:** In Workflow Editor app, you can create/refine/export/import a workflow.

### Workflows list

The Workflow Editor opens on the list of your workflows. The bar at the top holds:

- **New workflow**, **Import workflow**, **Chained workflows** (see [Chained Workflows](#chained-workflows)), and **Export selected workflow** (**Ctrl+E**).
- A **Search workflows** box that filters the list by name.
- The **Settings** (gear) icon (see [Settings](#settings)) and the **Help** (**?**) icon, whose menu holds **Documentation**, **About**, and **Report an Issue**.

Click **Name** or **Sort by modified** to sort the list. When you hover over or select a workflow, its row shows icons to **Edit** it, **Export** it, [create a desktop shortcut](#desktop-shortcuts), and open the **More** (⋮) menu. The **More** menu, which you can also open by right-clicking the row, offers **Edit**, **Export**, **Create shortcut**, **Rename**, **Create a copy**, and **Delete**.

> **Note:** After an update, cards above the list introduce new features, such as the [AI agent](#ai-agent-beta) and [workflow signing](#workflow-signing). Each card stays until you open it or dismiss it with its **X**.

### The editor window

When you open a workflow, the editor window shows the workflow's name, whether it is **Saved** or has **Unsaved changes**, and its [registration status](#registering-a-workflow) at the top. Below that is a toolbar:

- **Undo** and **Redo** (**Ctrl+Z** / **Ctrl+Y**), **Save** (**Ctrl+S**), **Export** (**Ctrl+E**), and **Test selected action**. When the window is narrow, these move into the **…** (**More actions**) menu.
- On the right: the action details toggle (see [Flow details pane](#flow-details-pane)), **Trigger** (see [Trigger condition](#trigger-condition)), **Variables** (see [Variables](#variables)), and **Run** (**F5**).

Below the toolbar, from left to right, are the **Actions** list, the **Flows** list, the [flow details pane](#flow-details-pane), and the **UI Elements** pane.

![The editor window](/images/vendor/workflow_automation/automation_app/workflow_environment.png)
> **Figure:** The editor window with a workflow open and one of its actions selected.

### Workflows

A workflow is a structured sequence of actions or tasks that are executed step by step to achieve a specific outcome. In automation systems, a workflow typically consists of a list of predefined activities—such as reading data, clicking buttons, entering text, or processing information—that are carried out in order, one after another. Each action depends on the completion of the previous step, creating a logical flow from start to finish.

#### Export a Workflow

To export a workflow, select it in the workflows list and click **Export selected workflow** in the top bar (or press **Ctrl+E**). You can also use the **Export** icon on the workflow's row or **Export** in its **More** menu. Inside the editor window, click **Export** in the toolbar.

A workflow can be exported in two formats:

- **`.json`**: for the Workflow Runner. If you have set up a [signing certificate](#workflow-signing), the file is signed as it is exported.
- **`.idwf`**: a package for importing the workflow into the Workflow Editor later. `.idwf` packages are never signed.

> **Tip:** To have the Workflow Runner run a workflow, you do not need to export it yourself. [Register it](#registering-a-workflow) instead: registering exports the workflow and registers the file in one step.

#### Import a Workflow

To import a previously saved workflow, click the `Import workflow` button and select an `.idwf` file. The imported workflow opens in Workflow Editor, where you can review, edit, test, and export it again.

> **Tip:** You can also import a workflow by dragging an `.idwf` file from your file explorer and dropping it onto the workflows window.

![Workflow Exportation](/images/vendor/workflow_automation/automation_app/workflow_export_import.png)
> **Figure:** The specified buttons can be used to export/import a workflow.

### Settings

Settings are saved for your Windows account, except **Startup** and the Java **Enabled for all users** option, which apply to the whole computer.

#### General

The **General** tab holds the following groups.

##### Appearance

**Theme** sets the look of the application: **Light** (the default), **Dark**, or **System**. **System** follows the Windows app mode and changes with it. The theme applies at once to every open Workflow Editor window. The Chained Workflows Designer uses it the next time it opens.

##### Updates

- **Check for updates automatically**: when enabled, the app checks for a newer version on its own.
- **Update channel**: which release channel to receive updates from:
  - **Stable**: recommended; only tested, stable releases.
  - **Latest**: the newest releases, which may be less thoroughly tested.
- **Check for updates**: check for a new version immediately.

##### Startup behavior for Workflow Runner

The **Startup** option controls whether the Workflow Runner starts automatically with Windows:

1. **Don't run at startup**: the Workflow Runner does not start automatically when the system starts.
2. **Run at startup**: the Workflow Runner starts automatically when the system starts.

The default setting is **Run at startup**. Changing this setting (either disabling or re-enabling it) requires elevated access, so you must run Workflow Editor as administrator before changing it.

##### Java applications

The **Enable Java Access Bridge** option controls whether the picker can capture UI elements from Java (Swing/AWT) applications:

- **Disabled**: Java applications are not supported.
- **Enabled for current user**: the Java Access Bridge is enabled for your account only.
- **Enabled for all users**: the Java Access Bridge is enabled for every account on the computer. This requires administrator rights.

> **Note**: After changing this option, restart any running Java applications so their UI elements become capturable.

##### Remote sessions list

The **Remote sessions** section lists the VDI sessions connected from this computer through the IDmelon VDI Bridge, and whether the Workflow Runner is installed in them. For how to work with them, see [Remote sessions](#remote-sessions).

#### AI

The **AI** tab holds the **AI agent (Beta)** settings. See [AI agent (Beta)](#ai-agent-beta).

#### Security

The **Security** tab holds the **Workflow signing** card. Click **Manage signing** to open the **Workflow signing** window. See [Workflow signing](#workflow-signing).

![Settings panel](/images/vendor/workflow_automation/automation_app/settings_expanded.png)
> **Figure:** The General tab of Settings.

### Trigger condition

The **trigger condition** determines *when* a workflow runs automatically. Set it using the **Trigger** button in the toolbar of the editor window. The condition you choose is saved with the workflow.

The available trigger conditions are:

| Trigger condition                    | When the workflow runs                                                               |
| ------------------------------------ | ------------------------------------------------------------------------------------ |
| **Security key presence (card tap)** | A registered security key (badge/card) is tapped on the reader.                      |
| **Application launch**               | A specific application (process) starts.                                             |
| **Screen unlock**                    | The Windows session is unlocked.                                                     |
| **Screen lock**                      | The Windows session is locked.                                                       |
| **User logon**                       | The user logs on to Windows.                                                         |
| **Transparent unlock**               | The workstation is unlocked transparently with the security key.                     |
| **Transparent lock**                 | The workstation is locked transparently with the security key.                       |
| **Window appear**                    | A window matching the criteria you define appears on the desktop.                    |
| **None**                             | Never on its own; runs only inside a [chained workflows](#chained-workflows) design. |

> The default trigger condition is **Security key presence (card tap)**.
>
> **Note:** Setting the trigger condition only records *when* the workflow should run. For the workflow to actually run automatically, [register it](#registering-a-workflow) with the Workflow Runner. For the **Security key presence (card tap)**, **Transparent unlock**, and **Transparent lock** triggers, registering also sets the workflow in Accesskey, which drives these triggers. See [Workflow Runner](#workflow-runner).
>
> **Note:** A workflow whose trigger condition is **None** is not registered on its own. It runs only as a step in a [chained workflows](#chained-workflows) design, or from a [desktop shortcut](#desktop-shortcuts).

#### Interrupting a running workflow

Only one workflow runs at a time. When you choose **Security key presence (card tap)**, **Application launch**, or **Window appear**, the **Stop a running workflow to start this one** option controls what happens if another workflow is still running:

- **Enabled** (the default): the running workflow is stopped and this one starts.
- **Disabled**: the running workflow is left alone and this trigger is skipped.

The other trigger conditions always stop the running workflow.

#### Application launch options

When you choose **Application launch**, configure the following:

- **Process to watch for**: pick a running process or type its name without the `.exe` extension (for example, `notepad`).
- **Ignore previously running processes**: when enabled, the workflow triggers for each newly started instance, even while another instance is already running. When disabled, it triggers only when the application goes from *not running* to *running*.

#### Window appear options

When you choose **Window appear**, describe the window to watch for. The criteria are combined, so a window must satisfy all of the ones you fill in:

- **Pick an open window**: an optional shortcut. Choosing a window that is open right now fills in the fields below with its values, which you can then adjust. The list of windows is refreshed each time you open the drop-down, so you do not need to close the Trigger Condition window to see a window you have just opened.
- **Process**: pick a running process or type its name without the `.exe` extension.
- **Window title**: the text to compare against the window's title, together with the match mode next to it:

  | Match mode   | How the title is compared                                                                     |
  | ------------ | --------------------------------------------------------------------------------------------- |
  | **Contains** | The title must contain this text. This is the default; leave the title empty to match any.    |
  | **Exact**    | The whole title must match.                                                                   |
  | **Wildcard** | `*` matches any text and `?` matches any single character (for example, `* - Google Chrome`). |
  | **Regex**    | A .NET regular expression, matched anywhere in the title.                                     |

  All of the modes ignore case.

- **Matching timeout (seconds)**: how long a newly opened window is given to take on the title you entered. Applications often open a window with a placeholder title and set the real one a moment later, so the window is not judged the instant it appears. The default is `10` seconds, and the value must be between `1` and `300`.
- **Advanced** → **Window class** (optional): the Win32 class name, for example `Chrome_WidgetWin_1`. Use it to tell a main application window apart from its dialogs and pop-ups.
- **Ignore windows that are already open**: when enabled (the default), every window opened from now on runs the workflow, even while another matching window is already open. When disabled, the workflow runs only for the first matching window and does not run again until every matching window has closed.

> **Note:** You must give at least one of **Process**, **Window title**, or **Window class**. A **Regex** title that is not a valid regular expression is rejected as well.
>
> **Note:** Windows that were already open when the trigger is armed never start the workflow, whichever way **Ignore windows that are already open** is set. Switching tabs inside an application is not a new window either, so a browser that retitles itself as you browse does not run the workflow again.
>
> **Note:** Only the windows of the signed-in user are watched, so this trigger does not fire while nobody is signed in.
>
> **Note:** The **Matching timeout** applies only to the title. A window whose **Process** or **Window class** does not fit is dismissed straight away, because those cannot change after the window is created.

#### Execution limit

The **Execution limit** option is available for the **Application launch** and **Window appear** triggers, and controls how many times the workflow may run:

- **No limit**: every time the trigger fires.
- **Once per login / unlock**: at most once per login session.
- **Specific number of times**: a fixed number of runs that you enter.

#### Screen lock and Transparent lock

The screen is locked while a **Screen lock** or **Transparent lock** workflow runs, so avoid actions that interact with the user interface, such as clicks, keystrokes, and UI element actions. They cannot reach the desktop and will fail. The Trigger Condition window shows a warning when you select one of these two conditions.

![Trigger condition window](/images/vendor/workflow_automation/automation_app/trigger_condition.png)
> **Figure:** Choosing when the automation starts in the Trigger Condition window.

### Actions

There are two types of actions:

1. **Element-based actions**: These actions depend on UI elements and operate on a specific element (e.g., clicking a UI element).
2. **Non-element-based actions**: These actions are not tied to UI elements and perform operations directly on the system (e.g., running an application).

Available actions are listed below.

The **Actions** list groups the actions into collapsible categories: **UI elements**, **Mouse and keyboard**, **Apps and windows**, **Conditionals**, **Loops**, **Flow control**, **Variables**, **Files and data**, and **System**.

> **Tip:** Use the **Search actions** box above the actions list to quickly filter the available actions by name.
>
> **Tip:** In an action's **UI element** field, double-click an element in the list to choose it.

#### Click on UI element

Simulates a mouse click on a specified UI element, allowing the automation process to interact with buttons, links, checkboxes, or other clickable components within the application interface.

**Input Parameters:**

| Parameter  | Type       | Required | Default    | Description                                    |
| ---------- | ---------- | -------- | ---------- | ---------------------------------------------- |
| UI element | UI element | Yes      | -          | The target element to click.                   |
| Click type | Enum       | Yes      | Left click | Allowed: Left click, Double click, Right click |

![Click on UI element action](/images/vendor/workflow_automation/automation_app/click_on_UI_element.png)
> **Figure:** Click on UI element action configuration.

#### Hover mouse over UI element

Moves the cursor over a UI element.

**Input Parameters:**

| Parameter  | Type       | Required | Default | Description                      |
| ---------- | ---------- | -------- | ------- | -------------------------------- |
| UI element | UI element | Yes      | -       | The target element to hover over |

#### Populate text field

Fills a text field with the entered text.

**Input Parameters:**

| Parameter       | Type       | Required | Default | Description                         |
| --------------- | ---------- | -------- | ------- | ----------------------------------- |
| UI element      | UI element | Yes      | -       | The target text field to populate   |
| Text to fill-in | String     | Yes      | Empty   | The text to enter in the text field |

> **Note**: This action can be applied to text-bearing elements: **Input**, **Combo Box**, **Text**, **Div**, and **Custom**.
>
> **Note**: You can use [variables](#variables) instead of static strings. For more details, see [variables](#variables).
>
> **Note**: **Text to fill-in** can be marked as [secure text](#secure-text) so that its value is masked in the Workflow Editor.

![Populate text field action](/images/vendor/workflow_automation/automation_app/populate_text_field.png)
> **Figure:** Populate text field action configuration.

#### Focus UI element

Sets the focus on a UI element.

**Input Parameters:**

| Parameter  | Type       | Required | Default | Description                        |
| ---------- | ---------- | -------- | ------- | ---------------------------------- |
| UI element | UI element | Yes      | -       | The target element to set focus on |

#### Get details of the UI element

Gets the value of a UI element's attribute.

**Input Parameters:**

| Parameter        | Type       | Required | Default | Description                                           |
| ---------------- | ---------- | -------- | ------- | ----------------------------------------------------- |
| UI element       | UI element | Yes      | -       | The target element to read details from               |
| Attribute name   | Enum       | Yes      | Id      | Allowed: Id, Name, Class, Enabled, ...                |
| Bind to variable | String     | Yes      | Empty   | The variable name where the attribute value is stored |

![Get details of the UI element action](/images/vendor/workflow_automation/automation_app/details_of_UI_element.png)
> **Figure:** Get details of the UI element action configuration.

#### Wait for UI element

Waits until a UI element appears on screen or disappears from it.

**Input Parameters:**

| Parameter  | Type            | Required | Default | Description                                    |
| ---------- | --------------- | -------- | ------- | ---------------------------------------------- |
| UI element | UI element      | Yes      | -       | The target element to wait for                 |
| To         | Enum            | Yes      | Appear  | Allowed: Appear, Disappear                     |
| Timeout    | Number (Double) | Yes      | 10      | Maximum wait time (in seconds) for the element |

> **Note**: With **Disappear**, the action waits until the element is no longer on screen. If the element is not on screen when the action starts, the action passes right away. If the element is still on screen when the timeout ends, the action fails.
>
> **Tip**: To wait for whichever of several UI elements appears first, use [Wait for first UI element](#wait-for-first-ui-element).

#### Send mouse click

Sends a mouse click event.

**Input Parameters:**

| Parameter   | Type         | Required | Default    | Description                                         |
| ----------- | ------------ | -------- | ---------- | --------------------------------------------------- |
| Mouse event | Enum         | Yes      | Left click | Allowed: Left click, Double click, Right click      |
| Delay       | Number (Int) | Yes      | 0          | Delay before sending the mouse event (milliseconds) |

#### Send keys

Sends keys to the UI element that is currently focused.

**Input Parameters:**

| Parameter    | Type         | Required | Default | Description                                    |
| ------------ | ------------ | -------- | ------- | ---------------------------------------------- |
| Text to send | String       | Yes      | Empty   | The text to send to the focused element/window |
| Delay        | Number (Int) | Yes      | 10      | Delay between keystrokes (milliseconds)        |

> To simulate a key press, use curly brackets {} (e.g., {enter}). For key combinations, wrap both keys in {} (e.g., {leftctrl}({A})).
>
> **Note**: You can insert modifiers or special keys using two combo boxes at the bottom of the text field.
>
> **Note:** For the modifiers, the second key must be added inside a ({}) (e.g., {leftctrl}({A}) for the select all shortcut).
>
> **Note:** You can also use variables as a part of the text (See [Variables](#variables)).
>
> **Note:** **Text to send** can be marked as [secure text](#secure-text). While the value is masked, the modifier and special key combo boxes are disabled, because the masked field has no caret to insert the key into.

Some common shortcuts:

- **Select all**: {leftctrl}({A})
- **Copy**: {leftctrl}({C})
- **Paste**: {leftctrl}({V})
- **Shift Delete**: {rightshift}({delete})

![Send keys action](/images/vendor/workflow_automation/automation_app/send_keys.png)
> **Figure:** Send keys action configuration.

#### Run application

Executes an application.

**Input Parameters:**

| Parameter                | Type   | Required | Default              | Description                                                                       |
| ------------------------ | ------ | -------- | -------------------- | --------------------------------------------------------------------------------- |
| Application path         | String | Yes      | Empty                | The executable file path                                                          |
| Command line arguments   | String | No       | Empty                | Additional arguments passed after the executable name                             |
| Working folder           | String | No       | Empty                | The working directory path for the application                                    |
| Window style             | Enum   | Yes      | Normal               | Allowed: Normal, Hidden, Minimized, Maximized                                     |
| After application launch | Enum   | Yes      | Continue immediately | Continue immediately, Wait for application to load, Wait for application to close |

> If you want to use the **ExitCode** variable for next actions, set the **After application launch** option to **Wait for application to load**.
>
> **Note**: **Application path**, **Command line arguments**, and **Working folder** all support [variables](#variables) like `%VariableName%`.

![Run application action](/images/vendor/workflow_automation/automation_app/run_application.png)
> **Figure:** Run application action configuration.

#### Window control

Updates the state of one or more windows that match the specified search criteria.

**Input Parameters:**

| Parameter        | Type       | Required | Default              | Description                                                                                  |
| ---------------- | ---------- | -------- | -------------------- | -------------------------------------------------------------------------------------------- |
| Find window mode | Enum       | Yes      | By window UI element | Allowed: By window UI element, By title or class, By window handle                           |
| Window           | UI element | No       | Empty                | Target window UI element (used when mode is **By window UI element**)                        |
| Window title     | String     | No       | Empty                | Window title (used when mode is **By title or class**), supports wildcards `?` and `*`       |
| Window class     | String     | No       | Empty                | Window class (used when mode is **By title or class**), supports wildcards `?` and `*`       |
| Window handle    | Variable   | No       | Empty                | The variable holding the window handle (used when mode is **By window handle**)              |
| Window action    | Enum       | Yes      | Focus on window      | Allowed: Focus on window, Move to background, Maximize window, Minimize window, Close window |

> **Note:** If multiple windows match the criteria, use **When multiple match** to control whether the action is applied to the first match only or to all matches.
>
> **Note:** In **By window handle** mode, pick one of the `WindowHandle` variables created by this workflow's [Display message](#display-message) actions, or type your own variable name. See [Window handle variables](#window-handle-variables).

##### Wildcards

In **By title or class** mode, both the **Window title** and **Window class** values support **wildcards**. Use wildcards when only **part** of the title or class is predictable, so you can match a window without typing its exact text. The available wildcard characters are:

| Wildcard | Match behavior                                      |
| -------- | --------------------------------------------------- |
| `*`      | Matches any sequence of characters, including none. |
| `?`      | Matches exactly one character.                      |

Matching is **case-insensitive**, and the **whole value** must match the pattern (not just part of it). For example:

- `*Notepad` matches any title that ends with `Notepad`.
- `Report *` matches any title that starts with `Report` (such as `Report 2026`).
- `Untitled - ?otepad` matches `Untitled - Notepad`.

> **Note:** Wildcards are simpler than [regular expressions](#regular-expressions) and are only available for the **Window title** and **Window class** in the Window control action. If you need more advanced pattern matching for a UI element, use a regular expression in the element selector instead.

![Window control action](/images/vendor/workflow_automation/automation_app/update_state_of_the_window.png)
> **Figure:** Window control action configuration.

#### Set variable

Set the value of a new or existing variable, create a new variable or overwrite a previously created variable.

**Input Parameters:**

| Parameter | Type              | Required | Default | Description                        |
| --------- | ----------------- | -------- | ------- | ---------------------------------- |
| Variable  | String            | Yes      | Empty   | A variable name (existing or new)  |
| Value     | String/Int/Double | No       | Empty   | The value assigned to the variable |

> **Note**: You can use [variables](#variables) in the form of %variable_name% for assigning values. For more details, see [variables](#variables).
>
> **Note**: Leave **Value** empty to clear the variable. The variable keeps existing but has no value (NULL), so the **Is empty** operator of the [If](#if) action is true for it. The flow then reads *Assign to variable '…' no value (NULL)*.
>
> **Note**: **Value** can be marked as [secure text](#secure-text) so that it is masked in the Workflow Editor.

![Set variable action](/images/vendor/workflow_automation/automation_app/set_variable.png)
![Set variable action - 2](/images/vendor/workflow_automation/automation_app/set_variable_to_variable.png)
> **Figure:** Set variable action configuration.

#### Increase variable

Increases the value of a variable by a specific amount.

**Input Parameters:**

| Parameter     | Type                | Required | Default | Description                                              |
| ------------- | ------------------- | -------- | ------- | -------------------------------------------------------- |
| Variable name | String              | Yes      | Empty   | The numeric variable to increase                         |
| Increase by   | Number (Int/Double) | Yes      | Empty   | A numeric value or a variable containing a numeric value |

> **Note**: Negative numbers can also be used to decrease the value of a variable.

#### Wait

Suspends the execution of the flow for a specific amount of seconds.

**Input Parameters:**

| Parameter | Type            | Required | Default | Description             |
| --------- | --------------- | -------- | ------- | ----------------------- |
| Duration  | Number (Double) | Yes      | Empty   | The duration in seconds |

> In addition to numbers, you can also make use of variables (See [Variables](#variables)).

#### Stop flow

Terminates the flow.

**Input Parameters:**

| Parameter   | Type | Required | Default | Description               |
| ----------- | ---- | -------- | ------- | ------------------------- |
| With status | Enum | Yes      | Success | Allowed: Success, Failure |

#### Lock workstation

Locks the workstation's display.

**Input Parameters:**

No inputs needed.

#### Clipboard

Interacts with the Windows clipboard. Use it to put text on the clipboard, clear the clipboard, or read the current clipboard text into a variable.

**Input Parameters:**

| Parameter        | Type   | Required | Default            | Description                                                                                                                   |
| ---------------- | ------ | -------- | ------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| Action           | Enum   | Yes      | Set clipboard text | Allowed: Set clipboard text, Clear clipboard content, Retrieve clipboard text                                                 |
| Clipboard text   | String | No       | Empty              | The text to place on the clipboard (used with **Set clipboard text**). Supports [variables](#variables) like `%VariableName%` |
| Bind to variable | String | No       | Empty              | The variable that receives the clipboard text (used with **Retrieve clipboard text**)                                         |

> **Note**: **Clipboard text** applies only to **Set clipboard text**, and **Bind to variable** applies only to **Retrieve clipboard text**. **Clear clipboard content** needs no additional input.
>
> **Note**: **Clipboard text** can be marked as [secure text](#secure-text) so that it is masked in the Workflow Editor.

![Clipboard action - 1](/images/vendor/workflow_automation/automation_app/clipboard_1.png)
![Clipboard action - 2](/images/vendor/workflow_automation/automation_app/clipboard_2.png)
> **Figure:** Clipboard action configuration.

#### Call Accesskey function

Calls an Accesskey function and retrieves its result. Select a function from the **Function name** drop-down; the window then shows that function's **Description**, its **Inputs**, and its **Outputs**.

**Input Parameters:**

| Parameter     | Type   | Required | Default | Description                         |
| ------------- | ------ | -------- | ------- | ----------------------------------- |
| Function name | String | Yes      | Empty   | The Accesskey function name to call |

**Function inputs and outputs:**

The **Inputs** depend on the selected function. Each input shows its data type in parentheses (for example, `String`, `Int32`, `Boolean`), and required inputs are marked with a red asterisk (`*`). The control used depends on the type:

- **Boolean** inputs are shown as a **checkbox** (for example, *Onboard If Doesn't Exist*).
- Other types (such as `String` and `Int32`) are shown as a **text field**.

Functions that authenticate the user also expose these inputs:

- **Wait for Security Key Presence** (Boolean): when checked, the call waits for the user to tap their security key before it runs.
- **Security Key Presence Timeout (Seconds)** (Int32): how long the call waits for that tap before it times out.
- **Clear Cached Security Key** (Boolean): when checked, the cached security key is cleared after the call, so the user must present the security key again for the next operation. Otherwise, the security key stays cached for 5 minutes.

The function's **Outputs** are stored in variables (shown as badges in the **Outputs** row, for example `username` and `password`) that you can use in later actions. See [Variables](#variables).

> **Note**: To test the function and see the result, after selecting the function and filling the required inputs, click the **Test** icon next to the function's drop-down.
>
> **Note**: A badge (or a card) must be cached during execution. So you need to tap your badge on the reader before testing this action.
>
> **Note**: If Accesskey fails to process the request, the workflow does not stop. The error details returned by Accesskey are stored in the workflow [variables](#variables), so you can check them with an [If](#if) action and decide how to continue.

![Call accesskey function action](/images/vendor/workflow_automation/automation_app/call_accesskey_function.png)
> **Figure:** Call accesskey function action configuration.

#### Run PowerShell script

Executes some custom PowerShell script and retrieves its output into a variable.

**Input Parameters:**

| Parameter | Type            | Required | Default | Description                                                        |
| --------- | --------------- | -------- | ------- | ------------------------------------------------------------------ |
| Script    | String          | Yes      | Empty   | The PowerShell code to execute (variables are resolved beforehand) |
| Timeout   | Number (Double) | Yes      | 0       | Maximum wait time in seconds (`0` means no timeout)                |

![Run powershell script action](/images/vendor/workflow_automation/automation_app/run_powershell_script.png)
> **Figure:** Run powershell script action configuration.

#### Display message

Shows a message dialog to the user and, optionally, captures which button they click into a variable.

**Input Parameters:**

| Parameter             | Type            | Required | Default      | Description                                                                                    |
| --------------------- | --------------- | -------- | ------------ | ---------------------------------------------------------------------------------------------- |
| Title                 | String          | No       | Empty        | The dialog title. Supports [variables](#variables) like `%VariableName%`                       |
| Message               | String          | Yes      | Empty        | The message body. Supports [variables](#variables)                                             |
| Icon                  | Enum            | Yes      | Information  | Allowed: Information, Warning, Error                                                           |
| Buttons               | Enum            | Yes      | OK           | Allowed: OK, Cancel, Dismiss, OK / Cancel, Yes / No, Yes / No / Cancel, Retry / Cancel, None   |
| Default button        | Enum            | Yes      | First button | The button focused by default: First button, Second button, Third button                       |
| Position              | Enum            | Yes      | Center       | Where the dialog appears on screen (Center, Top, Bottom, the four corners, and the side edges) |
| Auto-close (s)        | Number (Double) | No       | 0            | Seconds before the dialog closes on its own. Leave empty or `0` to wait for the user           |
| Always on top         | Boolean         | No       | false        | Keep the dialog above other windows                                                            |
| Don't wait for result | Boolean         | No       | false        | Show the dialog and continue the workflow immediately, without waiting for it to close         |
| Output variable       | Variable        | No       | Empty        | Stores the clicked button's text (empty if the dialog is dismissed or times out)               |

> **Note**: Use the **Output variable** with an [If](#if) action to branch the workflow based on which button the user clicked (for example, run different actions for **Yes** and **No**).
>
> **Note**: **None** shows the dialog without any buttons, for example a status message that closes on its own after **Auto-close** seconds, or one that a later [Window control](#window-control) action closes. With **None**, **Default button** is disabled.
>
> **Note**: **Don't wait for result** is available only for the dialogs whose outcome is known in advance: the single-button dialogs (**OK**, **Cancel**, and **Dismiss**) and **None**. When it is enabled, **Output variable** is disabled.
>
> **Note**: When the workflow ends or is stopped, the dialogs it opened that are still on screen are closed. A dialog shown with **Don't wait for result** therefore stays open only while the later steps run.
>
> **Note**: When **Don't wait for result** is enabled, the action also stores the dialog's window handle in a `WindowHandle` variable, so a later [Window control](#window-control) action can close the dialog. See [Window handle variables](#window-handle-variables).

![Display message action](/images/vendor/workflow_automation/automation_app/display_message_1.png)
![Display message action](/images/vendor/workflow_automation/automation_app/display_message_2.png)
> **Figure:** Display message action configuration.

#### Conditional Actions

Conditional actions are workflow steps that execute only when specific conditions are met. They are useful for tasks like checking the value of a variable, verifying whether an element exists on screen, or controlling the flow of automation based on dynamic criteria.

#### If

Checks if two values match.

**Input Parameters:**

| Parameter      | Type          | Required | Default      | Description                                          |
| -------------- | ------------- | -------- | ------------ | ---------------------------------------------------- |
| First operand  | String/Number | Yes      | Empty        | The first value, variable, or expression to compare  |
| Operator       | Enum          | Yes      | Equal to (=) | Comparison rule between first and second operands    |
| Second operand | String/Number | Yes      | Empty        | The second value, variable, or expression to compare |

> **Allowed operators:** Equal to (=), Not equal to (!=), Greater than (>), Greater than or equal to (>=), Less than (<), Less than or equal to (<=), Contains, Does not contain, Starts with, Ends with, Is empty, Is not empty, Is defined, Is not defined.
>
> **Note**: The **Is empty**, **Is not empty**, **Is defined**, and **Is not defined** operators take no second operand, so the second operand field is hidden when you select one of them.
>
> **Note**: Use **Is defined** or **Is not defined** to check whether a variable exists before you read it. With the other operators, the action fails when the first operand is not a defined variable.

![If action](/images/vendor/workflow_automation/automation_app/if.png)
> **Figure:** If conditional action configuration.

#### Else if

Starts a block of actions that run only if earlier `If` or `else if` checks fail, and this condition is true.

**Input Parameters:**

| Parameter      | Type          | Required | Default      | Description                                          |
| -------------- | ------------- | -------- | ------------ | ---------------------------------------------------- |
| First operand  | String/Number | Yes      | Empty        | The first value, variable, or expression to compare  |
| Operator       | Enum          | Yes      | Equal to (=) | Comparison rule between first and second operands    |
| Second operand | String/Number | Yes      | Empty        | The second value, variable, or expression to compare |

> **Allowed operators:** Equal to (=), Not equal to (!=), Greater than (>), Greater than or equal to (>=), Less than (<), Less than or equal to (<=), Contains, Does not contain, Starts with, Ends with, Is empty, Is not empty, Is defined, Is not defined.

#### Else

Starts a block of actions when none of the preceding `if` or `else if` conditions are met.

**Input Parameters:**

No inputs needed.

#### If UI element exists

Checks whether a UI element exists on the screen.

**Input Parameters:**

| Parameter     | Type            | Required | Default | Description                   |
| ------------- | --------------- | -------- | ------- | ----------------------------- |
| UI element    | UI element      | Yes      | -       | The target element to check   |
| If UI element | Enum            | Yes      | Exist   | Allowed: Exist, Doesn't exist |
| Timeout       | Number (Double) | Yes      | 2       | Search timeout in seconds     |

![If UI element exists action](/images/vendor/workflow_automation/automation_app/if_UI_element_exists.png)
> **Figure:** If UI element exists action configuration.

#### If file exists

Checks whether a file exists at a given path, and runs the nested actions when the condition is met.

**Input Parameters:**

| Parameter | Type   | Required | Default | Description                                                      |
| --------- | ------ | -------- | ------- | ---------------------------------------------------------------- |
| File path | String | Yes      | Empty   | Full path of the file to check. Supports [variables](#variables) |
| If file   | Enum   | Yes      | Exist   | Allowed: Exist, Doesn't exist                                    |

![If file exists action](/images/vendor/workflow_automation/automation_app/if_file_exists.png)
> **Figure:** If file exists action configuration.

#### Wait for first UI element

Waits for several UI elements at once and runs the steps of whichever one appears first. Use it when a screen can end up in different states. For example, after signing in, an application may show either its home page or an error message.

The action is a block made of:

1. The **Wait for first UI element** row.
2. One **When UI element appears** branch for each element, each followed by its own steps.
3. An optional **None appeared** branch, followed by the steps to run when none of the elements appears in time.
4. **End**.

**Input Parameters:**

| Parameter                                                          | Type                      | Required | Default | Description                                                                                                   |
| ------------------------------------------------------------------ | ------------------------- | -------- | ------- | ------------------------------------------------------------------------------------------------------------- |
| Timeout (s)                                                        | Number (Double)           | Yes      | 10      | How long to wait for one of the UI elements to appear. Must be `0` or more                                    |
| Then wait for the other UI elements too                            | Boolean                   | No       | false   | After an element's steps run, keep waiting for the elements listed after it (see below)                       |
| UI Elements                                                        | UI element (multi-select) | Yes      | -       | The UI elements to wait for. Each gets its own **When UI element appears** branch, in the order you tick them |
| Add a 'None appeared' branch for when none of them appears in time | Boolean                   | No       | true    | Adds the **None appeared** branch                                                                             |

How it runs:

- Every check looks for all of the elements. The branch of the first element found runs, and the other branches are skipped. If several elements are on screen at the same check, the one listed first wins.
- If none of the elements appears within the timeout, the **None appeared** branch runs. Without a **None appeared** branch, the workflow continues after **End**.
- With **Then wait for the other UI elements too**, after a branch runs the block waits again, this time only for the elements listed *after* the one found, and runs the branch of the next one that appears. This repeats until the last element. Each wait lasts up to the timeout; if none of the remaining elements appears in time, the workflow continues after **End**. Elements listed before the one found are not looked for again, and **None appeared** runs only if no element appeared at all.

> **Note**: To change the timeout or the **Then wait for the other UI elements too** option later, edit the **Wait for first UI element** row. To change the element of a branch, edit its **When UI element appears** row.
>
> **Note**: **When UI element appears** and **None appeared** are also in the **Conditionals** group of the Actions list, so you can add a branch to an existing block. A new **When UI element appears** branch must go before the block's **None appeared** branch, and a block can have only one **None appeared** branch, after all the others.
>
> **Note**: Disabled branches are ignored. If an element has [multiple selectors](#multiple-selectors), each of them is tried.
>
> **Note**: The block cannot be tested with **Test selected action**; run the workflow instead.
>
> **Note**: Add the UI elements to the workflow (with **Add UI element**) before adding this action.
>
> **Note**: The block cannot wait for UI elements captured in a remote session while the rest of the workflow runs on this computer. Run the whole workflow in the remote session instead (see [Remote sessions](#remote-sessions)).

![Wait for first UI element action](/images/vendor/workflow_automation/automation_app/wait_for_first_UI_element.png)
![Wait for first UI element block](/images/vendor/workflow_automation/automation_app/wait_for_first_UI_element_block.png)
> **Figure:** Wait for first UI element action configuration, and the block it creates in the flows list.

#### Loops

Loops are workflow actions that repeat a set of steps until a specified condition is met. They are useful for iterating over collections or repeatedly checking values.

##### For loop

Iterates a block of actions for a specific number of times.

**Input Parameters:**

| Parameter    | Type         | Required | Default | Description                                                 |
| ------------ | ------------ | -------- | ------- | ----------------------------------------------------------- |
| Start from   | Number (Int) | Yes      | Empty   | The starting value of the loop counter (variables allowed)  |
| End to       | Number (Int) | Yes      | Empty   | The ending value of the loop counter (variables allowed)    |
| Increment by | Number (Int) | Yes      | Empty   | The increment step for the loop counter (variables allowed) |

> **Note**: You can use variables instead of static numbers. For more details, see [Variables](#variables).

![For loop action](/images/vendor/workflow_automation/automation_app/for_loop.png)
> **Figure:** For loop action configuration.

##### Loop condition

Iterates a block of actions as long as a specific condition proves to be true.

**Input Parameters:**

| Parameter      | Type          | Required | Default      | Description                                          |
| -------------- | ------------- | -------- | ------------ | ---------------------------------------------------- |
| First operand  | String/Number | Yes      | Empty        | The first value, variable, or expression to compare  |
| Operator       | Enum          | Yes      | Equal to (=) | Comparison rule between first and second operands    |
| Second operand | String/Number | Yes      | Empty        | The second value, variable, or expression to compare |

> **Allowed operators:** Equal to (=), Not equal to (!=), Greater than (>), Greater than or equal to (>=), Less than (<), Less than or equal to (<=), Contains, Does not contain, Starts with, Ends with, Is empty, Is not empty, Is defined, Is not defined.

##### Next loop

Used inside a loop to skip the current iteration and jump directly to the next one when certain conditions are met.

##### Exit loop

Immediately terminates a loop when a specific condition is met, stopping any further iterations.

#### Read CSV from file

Reads a CSV file from your PC or system and loads it into a data table variable.

**Input Parameters:**

| Parameter            | Type     | Required | Default | Description                                                                                                        |
| -------------------- | -------- | -------- | ------- | ------------------------------------------------------------------------------------------------------------------ |
| CSV file path        | String   | Yes      | Empty   | Full path to the `.csv` file to read (you can also use the `select file` button on the right side for convenience) |
| First line is header | Boolean  | No       | false   | If enabled, the first row is treated as column names; otherwise, columns are auto-named (`Col 1`, `Col 2`, ...)    |
| Trim fields          | Boolean  | No       | false   | If enabled, trims leading/trailing spaces for each field value                                                     |
| Store result in      | Variable | Yes      | Empty   | Name of the variable that receives the output DataTable                                                            |

> **Note**: **CSV file path** supports [variables](#variables) like `%VariableName%`.

![Read CSV from file action](/images/vendor/workflow_automation/automation_app/read_csv_from_file.png)
> **Figure:** Read CSV from file action configuration.

#### Read text from file

Reads the entire content of a text file into a variable.

**Input Parameters:**

| Parameter        | Type     | Required | Default | Description                                                                                                            |
| ---------------- | -------- | -------- | ------- | ---------------------------------------------------------------------------------------------------------------------- |
| File path        | String   | Yes      | Empty   | Full path of the text file to read. Supports [variables](#variables) (or use the select-file button on the right)      |
| Encoding         | Enum     | Yes      | UTF-8   | Character encoding used to read the file. Allowed: System default, UTF-8, Unicode, Unicode (Big-Endian), ASCII, UTF-32 |
| Bind to variable | Variable | Yes      | Empty   | The variable that receives the file's text content                                                                     |

![Read text from file action](/images/vendor/workflow_automation/automation_app/read_from_file.png)
> **Figure:** Read text from file action configuration.

#### Find in data table

Searches a column in a source data table and stores matching rows in a new data table variable.

**Input Parameters:**

| Parameter            | Type     | Required | Default | Description                                                                            |
| -------------------- | -------- | -------- | ------- | -------------------------------------------------------------------------------------- |
| Data table           | Variable | Yes      | Empty   | Source variable containing the input DataTable                                         |
| Text to find         | String   | Yes      | Empty   | Text to search for in the selected column. Supports variable placeholders              |
| Column name or index | String   | Yes      | Empty   | Target column by exact name or zero-based index (`0`, `1`, ...)                        |
| All matches          | Boolean  | No       | false   | If enabled, returns all matching rows; otherwise, returns only the first matching row  |
| Match case           | Boolean  | No       | false   | If enabled, text comparison is case-sensitive                                          |
| Match entire cell    | Boolean  | No       | false   | If enabled, value must match the full cell text; otherwise, substring matching is used |
| Store result in      | Variable | Yes      | Empty   | Variable name that receives the output DataTable with matched rows                     |

![Find in data table action](/images/vendor/workflow_automation/automation_app/find_in_data_table.png)
> **Figure:** Find in data table action configuration.

#### Run subflow

Runs another subflow from the same workflow. Use this action to reuse a shared sequence of actions or to organize a large workflow into smaller, named parts. For more details on creating and managing subflows, see [Subflows](#subflows).

**Input Parameters:**

| Parameter | Type | Required | Default | Description                           |
| --------- | ---- | -------- | ------- | ------------------------------------- |
| Subflow   | Enum | Yes      | Empty   | The subflow to run from this workflow |

> **Note:** At least one subflow must already exist in the workflow before this action can be configured.
>
> **Note:** A subflow cannot call itself, either directly or indirectly through another subflow that is already running. This prevents unwanted infinite loops. If such a recursive call is detected, the workflow stops with an error.

![Run subflow action](/images/vendor/workflow_automation/automation_app/run_subflow.png)
> **Figure:** Run subflow action configuration.

#### Exit subflow

Ends the current subflow immediately and returns to the flow that called it. The remaining actions of the subflow are skipped, and the caller continues with the action after its [Run subflow](#run-subflow) action.

**Input Parameters:**

No inputs needed.

> **Note:** This action ends only the current subflow, not the whole workflow; to stop the workflow entirely, use [Stop flow](#stop-flow).
>
> **Note:** This action can be used only in a subflow. It appears in the actions list while a subflow tab is selected, and it cannot be added to the **Main** flow. Copying it into Main is skipped as well.

### Secure text

Some action fields hold values that should not stay visible on screen, such as a password or a PIN. These fields have a **lock** icon on their right side. Click the icon to display the value as secure text; click it again to display it as plain text. The lock icon is highlighted while the field is masked, and the field's content is shown as `••••••` both in the action window and in the flow description.

The fields that support secure text are:

- **Text to fill-in** in the [Populate text field](#populate-text-field) action.
- **Text to send** in the [Send keys](#send-keys) action.
- **Value** in the [Set variable](#set-variable) action.
- **Clipboard text** in the [Clipboard](#clipboard) action.

> **Note**: Displaying a value as secure text only masks it on screen. The value is still stored in the workflow file as plain text and is **not** encrypted.

![Secure text](/images/vendor/workflow_automation/automation_app/secure_text.png)
> **Figure:** A field whose value is displayed as secure text.

### Variables

Variables are placeholders that store values during workflow execution. These values can be reused across different actions, making workflows dynamic and flexible. To reference a variable in another action, use the format `%variable_name%`, which substitutes the stored value at runtime.

You can see the list of the currently generated variables by clicking the **Variables** (`{x}`) button in the toolbar of the editor window.

#### Define a variable

To define a new variable, select the `Set variable` action from the actions list.

To increase/decrease the value of a numeric variable, select the `Increase variable` action from the actions list.

> **Note**: Variable names are case sensitive.
>
> **Note**: The value of a variable can be updated multiple times in different flows.
>
> **Note**: When setting the value of a variable, make sure that its type is selected correctly according to its use. For example, in loops, the variable must be of type numeric. Otherwise, you will encounter an error when executing the workflow.
>
> **Note**: When choosing a variable name, make sure that you have not created it before; otherwise, it will be assigned the last value set for it and may cause interference.

#### Predefined variables

The variables `CardId` and `UserId` are reserved; one is the ID of the card tapped on the reader, and the other is the username of the card’s owner.

##### Window handle variables

Variable names that start with `WindowHandle` are reserved for window handles and cannot be used as ordinary variable names.

When a [Display message](#display-message) action has **Don't wait for result** enabled, the workflow continues while the dialog stays open, so the dialog needs to be closed later. The action stores the dialog's window handle in a numbered `WindowHandle` variable: `WindowHandle1` for the first such action in the workflow, `WindowHandle2` for the next, and so on. To close that dialog, add a [Window control](#window-control) action, set **Find window mode** to **By window handle**, select the matching `WindowHandle` variable, and set **Window action** to **Close window**.

#### Variable scope

To use a variable in an action, it must be defined in the previous flows.

When a variable is defined, it remains available throughout the workflow execution.

#### Variable types

A variable can be of type string, number, or a JSON string. A variable can be assigned different values during the execution of a workflow.

#### Using variables in actions

To access a variable in an action, use the format `%var_name%`. For example, if you have defined a variable named `username`, and you want to fill it in a text field, select the `Populate text field` action from the actions list, and set the value of the `Text to fill-in` to `%username%`. When the workflow is running, it will be replaced with the actual value of the username.

- To access values from a **JSON variable**, use dot notation.

Example JSON
>
>
> {>   "user": {>     "id": 123,>     "name": "user1">   }> }
>

If the variable name is `X`:
`X.user.id` -> `123`
`X.user.name` -> `user1`

- To access values from a **data table**, use row/column indexing.

Example data table:

  | id  | name |
  | --- | ---- |
  | 123 | abc  |

Syntax:
`X[row][columnNameOrIndex]`

Examples:
`X[0]['id']` -> `123`
`X[0][1]` -> `abc`

#### Insert a variable into a field

Fields that accept variables have a **variable** icon on their right side. Click it to open the list of the variables defined in the workflow, filter the list with the search box, and select one to insert it into the field wrapped in `%` (for example, `%username%`) at the cursor position. This saves typing the name and avoids typos.

> **Note**: Fields that also support [secure text](#secure-text) show the variable icon next to the lock icon, and the picker works whether the value is displayed as plain or secure text.

#### Shared variables

In the **Variables** panel, each variable has a **Shared** checkbox. Shared variables are passed to the next workflows in a [chained workflows](#chained-workflows) design: when the workflow finishes, the values of its shared variables travel along the connections and become available to the workflows that run after it.

A workflow also keeps its own shared variables between its own runs. When it runs again inside the same design, it starts with the values it shared the last time, so it can carry state (a counter, for example) from one run to the next. This applies to every workflow except one whose trigger condition is **None**, and the remembered values are discarded when the registered design changes or the Workflow Runner service restarts.

> **Note**: Sharing a variable only matters inside a chained design. In a workflow that runs on its own, the setting has no effect.
>
> **Note**: Values arriving from a preceding workflow take precedence over the ones the workflow remembers from its own previous run.
>
> **Note**: The trigger context variables `UserId` and `CardId` always take precedence over incoming shared variables with the same name.

![Shared variables](/images/vendor/workflow_automation/automation_app/shared_variables.png)
> **Figure:** Marking a variable as shared in the Variables panel.

### UI Elements

A UI element (User Interface Element) is a distinct, identifiable component of a software interface that an automation process can recognize, interact with, and manipulate during execution.
For example, buttons, text boxes, hyperlinks, or images are UI elements.

You can add these elements to the workflow and perform actions (like clicking) on them.

To add UI elements to the workflow, click the **Add UI element** button at the top of the **UI Elements** pane. To capture UI elements inside a VDI session instead, click the arrow next to the button and select **Add from remote session** (see [Remote sessions](#remote-sessions)).

#### UI Element Picker

When you click **Add UI element**, the **UI Element Picker** window opens on the **Capture** tab.

On the **Capture** tab, add elements directly from the target app:

1. Point at the target UI element until a red highlight rectangle appears.
2. Confirm the element label shown at the top of the rectangle.
3. Press and hold **Ctrl**, then **left-click** to add that element to the **Captured** list.
4. When you have captured all the elements you need, click **Add to workflow**.

Select an element in the **Captured** list to see its selector path and picture. To remove an element from the list, select it and click the remove button or press **Delete**.

> Some UI controls include nested child elements (for example, a button that contains a text element). The picker highlights the control under the pointer; when that is an empty placeholder, it picks the smallest capturable control there that is on screen. Always verify the highlighted element name before adding, so you capture the correct one.

#### Inspector Mode

Use the **Inspect** tab when pointing is difficult or when you need more precise selection.

1. Click the **Inspect** tab in the picker window.
2. In the **Open windows** tree, expand the target window and its child nodes to find the exact UI element.
3. Select a concrete element (not a container/placeholder). The **Selected element** panel shows its **Name**, **Control type**, **Automation ID**, **Class**, and **Process**, and the element is highlighted on screen.
4. Click **Add to the list** to add it to the **Captured** list.
5. If the UI tree changes, click the refresh icon next to **Open windows** to reload the tree.
6. Click **Add to workflow** once you have added all of the intended elements.

> The picker prevents duplicate additions of the same element path.  
> If **Add to the list** is disabled, choose a valid supported UI element node.

![UI element picker](/images/vendor/workflow_automation/automation_app/UI_element_picker.png)
> **Figure:** The UI element picker environment.

#### Java application support

The picker can also capture UI elements from **Java (Swing/AWT) applications** through the **Java Access Bridge**. Enable it during installation (the **Java application support** component), or later from [Settings](#java-applications), where you can choose to enable it for the current user or for all users.

#### UI Element Selector

UI elements are organized in a hierarchical tree structure, where each element is represented as a node with parent–child relationships. The root node typically corresponds to the application window, and all interface components—such as panels, buttons, and text fields—are arranged beneath it in nested layers. To access or interact with a specific element, the automation process must traverse the correct path through the tree, starting from the root and moving step by step down to the target node.

Therefore, in order to find an element properly, it is necessary to set attributes that will help in the process of finding it. For example, to find a browser window, we can find it by searching for the process name and title of that window.

To edit selectors of a UI element, double-click on the element that exists in the elements tree. The element selector window will appear, which contains:

- **Selectors**: The list of selectors defined for the element (see [Multiple selectors](#multiple-selectors)).
- **Elements**: Contains all intermediate elements—such as window, panels, groups, or parent controls—that lead to the target element.
- **Attributes**: Contains all attributes of the selected element that help in finding the correct element. You can edit the desired attribute's value.

> **Note**: To exclude an element from the search operation, **uncheck** it. When you uncheck a step in the elements list, that step is **removed from the effective selector path**. The saved path only includes **active** steps. Use this when an intermediate container is optional, duplicated, or unstable.
>
> **Note**: To exclude an attribute from matching during search, **uncheck** it. When you uncheck an attribute, that step **remains** in the path, but matching **ignores** that property. Only attributes that are **enabled** and have a **value** participate in the search.
>
> **Note**: The **Ordinal** attribute identifies an element by its **position** among sibling elements that match the same selector. Enable it only when a selector still matches more than one element and you need to target a specific one (for example, the second matching row). Prefer more distinctive attributes first, because ordinal positions can change if the interface layout changes.

**Guidance:** Disable a **whole element** when the hierarchy level is wrong or unnecessary. Disable an **attribute** when the property is volatile (titles, generated IDs) but the element itself is still the right node type and position in the tree.

> **Note**: If you want to create a workflow that is going to run on other systems, be careful when choosing the selector and attributes so that the values are not dependent on your system.
> For example, when the root view of an element is a window, the title of that window is browser-tab-dependent, so you can uncheck the Name attribute to avoid mismatches.

##### Editing the elements of a selector

Besides checking and unchecking the captured steps, you can change the path itself. The **Elements** panel offers:

- **Add element**: the **+** button next to the **Elements** heading inserts a new step below the selected one.
- **Duplicate**, **Change**, and **Delete**: available from the three-dot menu at the end of each element row.
- **Reorder**: drag an element row to a new position in the list.

**Add element** and **Change** open a small editor window where you set the step's **Type** (the UI element type, such as **Window**, **Pane**, or **Button**) and its **Id**, **Class**, and **Name** attributes. Every other attribute stays in the **Attributes** panel of the selector window.

> **Note**: When you change the type of an existing element, the attributes that the new type also has are carried over, and the ones it does not have are dropped.
>
> **Note**: The first and last elements are always part of the path: the first anchors the search and the last is the element the action works on. They cannot be unchecked, and adding, deleting, or reordering elements keeps this in step.
>
> **Note**: A selector must keep at least one element, so **Delete** is unavailable when only one is left.

##### Multiple selectors

A single UI element can have more than one selector. This is useful when the same element can be identified in different ways depending on the situation (for example, the target app looks slightly different across versions, layouts, or machines). When the workflow runs, the enabled selectors are tried in order, and the first one that locates the element on screen is used.

The **Selectors** panel of the element selector window lets you manage the selectors of the element:

- **Add** a new selector using the **Add selector** button.
- **Test**, **Duplicate**, **Rename**, **Move up/Move down**, or **Delete** a selector from its context menu.
- Select a selector to view and edit its **Elements** and **Attributes**.

> **Note:** Each selector is an independent path with its own elements and attributes. Order your selectors so that the most reliable one comes first. Provide alternative selectors only when a single one cannot reliably match the element in every situation.

##### Regular expressions

Attribute values support **Regular Expressions**. To match an attribute with a regular expression, set the attribute's **Operator** to **Regular Expression** and enter the pattern as its value. Choose regular expressions when the property is still the right one but only a **pattern** is stable, meaning only **part** of the value is predictable. For example:

- Window or tab titles that include a **file name**, **tab title**, or **counter**.

- Labels with **dates**, **IDs**, or **user-specific** suffixes.

> **Note**: For example, to match any window whose title starts with `Report` and ends with `.pdf`, you could use a pattern like `^Report.*\.pdf$`. Matching uses case-insensitive regex. [Use this documentation for more information on syntax and behavior.](https://learn.microsoft.com/en-us/dotnet/standard/base-types/regular-expressions)

##### Variables in values

Attribute values can support **workflow variables** where the product substitutes placeholders before matching. Use that for data that is not fixed at authoring time.

##### Stability and portability

Not all attributes are equally stable across **machines**, **sessions**, or **user actions**:

- **Same machine, different situation:** focus, open tabs, document name, list order, and dynamically generated lists can change **Name**, **Text**, or **Id** without changing computers.

- **Different machines:** paths in titles, localization, scaling, and process naming can differ.

- **Id** may be an intentional stable id, or it may be **generated** when the UI is data-driven; treat it as stable only after you verify it across scenarios.

- **ProcessName** helps distinguish hosts but is environment-dependent if executables or hosting differ.

**Practical approach:**

1. Start from the capture and **test** the selector in realistic conditions (other tabs, other data).

2. If matching fails, decide whether the failing constraint is **wrong in principle** (uncheck attribute or step) or **partially predictable** (use **Contains** / **Starts with** / **regex**).

3. Prefer the **shortest** set of constraints that still identifies the control **uniquely**.

##### Test selectors

To make sure the selector is set correctly, click the `Test` button at the top of the selector window. If the element is located on the screen and found, a red rectangle will appear around it.

![UI element selector](/images/vendor/workflow_automation/automation_app/UI_element_selector.png)
> **Figure:** The UI element selector environment.

#### UI element tree view

UI elements are shown in a tree, grouped under their window. The tree view provides several aids to help you keep elements organized and connected to your flows:

- **Element icons**: Each element shows an icon representing its type (button, input, checkbox, and so on), making it easier to identify elements at a glance.
- **Relationship highlighting**: When you select a UI element in the tree, every flow that uses that element is highlighted in the flows list, and the view scrolls to the first matching flow. This helps you see exactly where an element is used.
- **Attention icon for unused elements**: An attention icon appears next to any UI element that is not used by any flow, so you can quickly spot and clean up elements that are no longer needed.
- **Context menu**: Right-click an element to **Rename** or **Delete** it.

#### Deleting a UI element

To delete a UI element from the tree, select the element and press the keyboard **Delete** key or select the delete option from the context menu.
To delete all UI elements of a window, select and delete the window.

> **Note**: When you delete an element, all related flows (element-based actions) will be deleted too.

![UI element Tree View](/images/vendor/workflow_automation/automation_app/UI_element_tree_view.png)
> **Figure:** The UI element tree view environment.

### Flows

A flow is an action with specific parameters and conditions that will be executed one by one when the workflow starts.

You can see the list of flows in the middle section of the workflow editor. Each flow shows a **line number** so you can easily reference and locate actions within the workflow. Conditional and loop blocks are marked with a guide line that runs from the block's first row down to its **End** row, so you can see where each block starts and ends.

Some commands are defined for flows that you can use by clicking the right mouse button on a selected row or rows.

Below is the list of the available commands:

#### Run from here

To test the workflow from a specific row, select the target row and then select **Run from here**. The command is also in the [flow details pane](#flow-details-pane) (**Alt+F5**).

#### Moving flows

You can move a flow up or down using the **Move up** and **Move down** commands.

> You can also move one or multiple flows to any rows using mouse drag and drop.
> For some special actions like **Else if**, **Else**, **Next loop**, **Exit loop**, and **End** block, the order of the flows must be respected.

#### Cut, copy, and paste flows

You can duplicate flows using the **Copy** and **Paste** commands (**Ctrl+C** and **Ctrl+V**), and move them using **Cut** (**Ctrl+X**) and **Paste**.

You can also paste flows into another workflow that is open in the Workflow Editor. The UI elements that the pasted actions use are added to that workflow too, together with their images. An element the workflow already has (the same element, for example in a copy of the workflow, with unchanged selectors) is reused instead of being added again. An element captured separately in each workflow is added again.

> **Note**: For actions that contain variables, make sure variables with the same name do not cause conflicts.
>
> **Note**: If the pasted actions run [subflows](#subflows) that the other workflow does not have, a **Subflow not found** message lists them. Add those subflows to the workflow, or edit the actions.
>
> **Note**: Actions whose UI element was deleted can be pasted only back into the workflow they were copied from.

#### Disable/Enable flows

If you want to disable a flow temporarily to prevent it from running, select **Enable/Disable action**.

> **Note**: A disabled flow will be ignored from the exported workflow.

#### Comment a flow

You can attach a comment to any flow to document what it does or why it is needed. Right-click the flow and select **Comment**, then enter your note. A comment icon appears on the flow, and hovering over it shows the comment text.

> **Note**: Comments are for documentation only and do not affect how the workflow runs.

![Comment Example 1](/images/vendor/workflow_automation/automation_app/flow_comment_1.png)
![Comment Example 2](/images/vendor/workflow_automation/automation_app/flow_comment_2.png)
> **Figure:** A Comment for a flow.

#### Undo/Redo

You can undo and redo changes you make to the flows (such as adding, moving, editing, or deleting actions) using the **Undo** and **Redo** icons in the toolbar, or the **Ctrl+Z** (undo) and **Ctrl+Y** (redo) keyboard shortcuts.

#### Run/Stop workflow

To test the workflow, click the **Run** button at the right of the toolbar (or press **F5**), and to stop it, click it again. If a remote session with the Workflow Runner is connected, you are asked where the workflow should run; the same applies to **Test selected action** (see [Remote sessions](#remote-sessions)).

While the workflow is running, the flows list shows the execution progress:

- A **green arrow** marks the flow that is currently running.
- A **red cross** marks a flow that failed during execution. Hover the mouse over the red cross to see the error message for that flow.

#### Test Selected Action

To test the selected flow, click the **Test selected action** button in the toolbar. When the window is narrow, the button is in the **…** (**More actions**) menu.

> **Note**: When you select multiple flows, this event only affects the first selected flow.

#### Flow details pane

When you select a flow, the details pane to the right of the flows list shows what the action does:

- The action's name, its step number, and its category, and a **Disabled** badge if the flow is disabled.
- A description of the action.
- **UI element**: the element the action works on, with its name and picture.
- **Settings**: the action's parameters and their values.
- **Output variables** and **Comment**, when the action has them.

Click **Edit** to open the action's window, or **Run from here** (**Alt+F5**) to run the workflow from this flow.

To show or hide the pane, click the action details icon in the toolbar (**Show the action details** / **Hide the action details**). The pane is shown by default, and your choice is remembered.

![Flow details pane](/images/vendor/workflow_automation/automation_app/flow_details_pane.png)
> **Figure:** The flow details pane.

### Subflows

Subflows let you split a large workflow into smaller, named parts and reuse a shared sequence of actions. Every workflow has a **Main** flow, which is the entry point that runs when the workflow starts. In addition to Main, you can create one or more subflows.

Subflows are shown as tabs above the flows list. The **Main** tab is always present; each subflow you create appears as an additional tab.

#### Creating and managing subflows

1. Click the **Add subflow** button (the **+** next to the tabs) to create a new subflow.
2. Enter a **name** for the subflow and choose its **Scope** (see below).
3. Select a subflow's tab to edit its flows, just like you edit the Main flow.

Right-click a subflow tab to **Move left**, **Move right**, **Rename**, **Clone**, or **Remove** it.

> **Note**: The name **Main** is reserved for the main flow, and each subflow must have a unique name.

#### Running a subflow

A subflow does not run on its own. To run it, add a [Run subflow](#run-subflow) action to the Main flow (or to another subflow) and select the subflow to run.

#### Subflow scope

When you create a subflow, you choose how it handles [variables](#variables):

- **Local**: The subflow runs with its own isolated copy of the variables. Any variable changes made inside the subflow are discarded when it finishes, so they do not affect the caller. Use this to keep a reusable subflow self-contained.
- **Global**: The subflow shares variables with the rest of the workflow. Variable changes made inside the subflow persist after it returns. Use this when the subflow is meant to produce results for the caller to use.

> **Note**: The scope is chosen when the subflow is created and cannot be changed afterward.

![Subflows Example](/images/vendor/workflow_automation/automation_app/subflows.png)
> **Figure:** A subflow that runs Google Chrome.

### AI agent (Beta)

The AI agent creates and changes a workflow's steps for you. Describe what you want in plain language, for example *"Open Notepad, type the user name, and save the file"*, and the agent adds, changes, or deletes the steps in the flow. It can also set the workflow's trigger condition and, if you allow it, fix how the workflow's UI elements are found.

The agent works with an AI model from a provider you choose and pay for yourself, such as Anthropic (Claude), OpenRouter, or any OpenAI-compatible service. This includes a model that runs on your own computer, such as Ollama or LM Studio.

#### Setting up the AI agent

1. In the workflows list, click the **Settings** (gear) icon and open the **AI** tab.
2. In the **AI agent (Beta)** card, choose the **Provider**:
   - **OpenAI-compatible** (the default): enter the **Base URL**, which is the address before `/chat/completions`. For example, `http://localhost:11434/v1` for Ollama on this computer, `https://generativelanguage.googleapis.com/v1beta/openai` for Google Gemini, or `https://api.groq.com/openai/v1` for Groq.
   - **Claude**: create an API key in the Claude Console (**platform.claude.com** > **API keys**).
   - **OpenRouter**: create an API key at **openrouter.ai/keys**.
3. Enter the **API key** and click **Save key**. A local server such as Ollama or LM Studio needs no key. Only one key is saved, and it is used by whichever provider is selected, so save the new provider's key whenever you change **Provider**.
4. Enter the **Model** as the provider names it (for example `claude-opus-5-5`), or click **Load models** and pick one from the list. The model must support tool calling; larger models follow the workflow's rules better.
5. Choose whether to **Share UI element selectors** (see below).
6. Click **Test connection** to check the settings.

> **Note**: The API key is encrypted for your Windows account and is never shown again after you save it. To delete it, click **Remove**.
>
> **Note**: Changing the provider, the base URL, the model, the key, or the **Share UI element selectors** option starts a new conversation with the agent.

![AI agent settings](/images/vendor/workflow_automation/automation_app/ai_agent_settings.png)
> **Figure:** Setting up the AI agent.

#### Using the AI agent

Once the agent is set up, a sparkles button appears at the right of the **Flows** header in the editor window (tooltip **AI agent: create or change steps by asking**). Click it to open the agent panel at the top of the **Flows** pane, above the flow tabs.

1. Type your request in the box (**Ask the AI agent to create or change steps…**) and press **Enter** to send it. Press **Shift+Enter** to start a new line.
2. The agent works on the flow tab that is open (**Main** or a subflow). Each change it makes is listed in the conversation, for example *Added steps 3-5* or *Changed step 4*, and appears in the flow right away.
3. When the agent needs more information, it asks you a question. Click one of the suggested answers or type your own.
4. To stop the agent, click **Stop**. The changes made so far stay in the flow.

Everything the agent changes in one request is undone with a single **Undo** (**Ctrl+Z**). A change to the trigger condition is not undone this way; change it back with the **Trigger** button.

To start over, click the trash icon (**New conversation**); the flow keeps its changes. Press **Esc** to close the panel without losing what you typed. The panel header shows the model in use, the tokens used, and the cost when the provider reports it.

> **Note**: The agent cannot capture new UI elements. Add them with **Add UI element** first, then ask the agent to use them.
>
> **Note**: The agent cannot run or test the workflow. Check the changes it made, then run the workflow yourself.
>
> **Note**: The agent is instructed to add **Run PowerShell script**, **Run application**, and **Lock workstation** steps only when you ask for them. Check for such steps before you run the workflow.
>
> **Note**: A single request stops after 30 calls to the model, with the message *The agent stopped after many steps*. Check the flow, then ask the agent to continue if needed.

![AI agent](/images/vendor/workflow_automation/automation_app/ai_agent.png)
> **Figure:** Asking the AI agent to create steps.

#### What is sent to the AI provider

When you use the agent, the following is sent to the AI provider you chose: your requests, the workflow's name, its steps with their parameters and comments, its subflow names, the names and types of its UI elements, its variable names, and its trigger condition.

- **Secure text** and passwords entered in **Call Accesskey function** steps are never sent; they are replaced with `••••••`.
- With **Share UI element selectors** enabled (the default), the agent can also read, change, and test how the UI elements are found. Their selector values (window titles, element names, IDs, and process names) are then sent to the provider as well. Disable the option to send only the elements' names and types.
- To keep all data on your computer, use a local model server, such as Ollama, with the **OpenAI-compatible** provider.

> **Note**: Follow your organization's policy on which AI providers may receive this information before you set up the agent.

### Report an issue

If something does not work as expected, you can send a report to IDmelon support from the app. Click the **Help** (**?**) icon at the top right of the workflows list and select **Report an Issue**.

In the **Report an Issue** window:

1. Describe the problem in the **What went wrong?** box. This field is required.
2. Leave **Include application logs** selected to attach the IDmelon Accesskey and Workflow Automation logs.
3. Optionally select **Include workflows**, then tick the workflows you want to attach as `.idwf` packages.
4. Click **Send**.

The report is delivered through IDmelon Accesskey.

> **Note**: Attached workflows may contain sensitive data, so review your selection before sending.
>
> **Note**: If the report cannot be sent, it is saved as a `.zip` archive in the **IDWA_temp** folder on your desktop, and the app offers to open the containing folder so that you can email the archive to `support@idmelon.com` yourself.
>
> **Note**: The Workflow Editor writes its log to `C:\ProgramData\IDmelon\Workflow Automation\Logs\editor_logs.log`, next to the logs of the other Workflow Automation components.

## Chained Workflows

A **chained workflows design** links several workflows together so that finishing one starts the next. Each workflow keeps its own actions and trigger condition, and the design decides the order they run in and what happens when one of them fails.

Use it when a task is too large for a single workflow, or when the next step depends on whether the previous step succeeded. For example, sign in, then open an application on success, or show an error message on failure.

### Chained Workflows Designer

Designs are created in the **Chained Workflows Designer**, a separate app installed with Workflow Automation. You can open it in three ways:

- Click the **Chained workflows** button in the bar at the top of the workflows list.
- Use the **Chained Workflows Designer** shortcut in the Start menu, or on the desktop if the **Desktop shortcuts** component was installed.
- Double-click an existing `.idcwf` design file.

![Chained Workflows Designer](/images/vendor/workflow_automation/automation_app/chained_workflows_designer.png)
> **Figure:** The Chained Workflows Designer with a design on the canvas.

#### Building a design

The canvas (designer pane) always contains two fixed rectangles, **Start** and **Finish**. Between them you place the workflows:

1. Drag (or double-click) a workflow from the list onto the canvas. It appears as a rectangle.
2. Hover over a rectangle and drag from one of its edge points to another rectangle to connect them.
3. Connect **Start** to the workflow that begins the chain.
4. Connect the last workflow to **Finish**.

Scroll to zoom, and drag the background to pan.

Every workflow rectangle has two outputs:

| Output         | When it is followed                 |
| -------------- | ----------------------------------- |
| **On Success** | The workflow finished successfully. |
| **On Failure** | The workflow ended with a failure.  |

Connect each output to whichever workflow should run next; you can leave an output unconnected if nothing should follow it.

#### Entry workflows

A workflow connected directly from **Start** is an **entry workflow**: it is the one that can start the chain on its own, using its own [trigger condition](#trigger-condition). It can use any trigger condition except **None**. A connection from **Start** only arms the workflow with its own trigger, and **None** never fires, so a **None** workflow placed there would never run. Every other workflow in the design runs only when a connection leads to it, no matter what its own trigger condition is.

Connecting **Start** to more than one workflow creates several independent entries, each starting its own chain when its trigger fires.

For a workflow that should never start on its own, set its trigger condition to **None** in the Workflow Editor. Such a workflow runs only through the chain, and it is the only kind that can be placed on the canvas more than once.

#### Validating a design

Click **Validate** to check the design before you save it. Validation reports errors that prevent the design from running, such as:

- The design contains a loop and would run forever.
- A workflow file referenced by a rectangle no longer exists.
- A workflow (other than one with the **None** trigger) is placed more than once.
- Two workflows use the same single-instance trigger condition (**Security key presence (card tap)**, **Screen unlock**, **Screen lock**, **Transparent unlock**, **Transparent lock**, or **User logon**).
- Two **Application launch** workflows watch the same process.
- Two **Window appear** workflows watch for the same window.
- A **Window appear** workflow has no window criteria, or its title is an invalid regular expression.

It also reports warnings for things that are allowed but probably unintended, such as a workflow that cannot be reached from **Start**, or one with no path to **Finish**.

#### Saving a design

**Save** writes the design as an `.idcwf` package. The package is self-contained: it holds the design plus a copy of every workflow it uses, so it can be moved to another computer without the original workflow files.

If you have set up a [signing certificate](#workflow-signing), the design and every workflow in it are signed when you save.

### Running a chained workflows design

To put a design into service, register it with [`automationcli`](#registering-a-chained-workflows-design):

```bash
automationcli chained set --path "C:\ProgramData\IDmelon\Workflow Automation\workflows\sample.idcwf"
```

Add `--user "NAME"` to apply the design to a single Windows user instead of every user on the machine, or `--exclude "NAME,NAME"` to apply it to every user except the ones listed.

The Workflow Runner then arms only the design's entry workflows. When an entry's trigger fires, the chain runs one workflow at a time, following the **On Success** and **On Failure** connections until it reaches **Finish** or runs out of connections.

[Shared variables](#shared-variables) travel along the connections, so a workflow can pass values to the workflows that run after it.

> **Note**: A chained design and individually registered workflows cannot be active at the same time. A design cannot be set while workflows are registered individually, and while a design is set, individually registered workflows are ignored and `automationcli workflows add` is blocked. Remove the design to go back to running workflows individually. [Desktop shortcuts](#desktop-shortcuts) are the exception: they keep working while a design is set.
>
> **Note**: You can set one design per Windows user, or a single design for all users, but not both at once.

## Workflow Runner

Workflow Runner is a Windows **service** (**IDmelon Workflow Runner**) that runs your registered workflows automatically, based on each workflow's [trigger condition](#trigger-condition). It is installed as the **Workflow Runner** component of the Workflow Automation setup (selected by default), runs in the background for all users, and starts with Windows.

To make a workflow run automatically:

1. In the Workflow Editor, set the workflow's [trigger condition](#trigger-condition).
2. Click the **Register** chip next to the workflow's name at the top of the editor window, and register the workflow (see [Registering a workflow](#registering-a-workflow)).

Registering saves the workflow, exports it as a `.json` file, and registers that file with the runner. For the **Security key presence (card tap)**, **Transparent unlock**, and **Transparent lock** triggers, it also sets the workflow in Accesskey, which drives these triggers.

You can also register an exported workflow from the command line with [`automationcli`](#registering-workflows-with-automationcli), for example in deployment scripts (see [Deploying Workflow Automation](../deploy_workflow_automation/)).

To run a workflow on demand, create a [desktop shortcut](#desktop-shortcuts) for it. To run several workflows one after another instead of individually, register a [chained workflows](#chained-workflows) design (see [Registering a chained workflows design](#registering-a-chained-workflows-design)).

> You can control whether the runner starts with Windows from the Settings panel (see [Startup behavior for Workflow Runner](#startup-behavior-for-workflow-runner)).
>
> **Note**: The runner checks the signature of every workflow it registers and runs, according to this computer's signature policy. See [Workflow signing](#workflow-signing).
>
> **Note**: Workflows run in the session of the user signed in at the computer's console. If nobody is signed in there, they run in the active Remote Desktop session, as long as there is only one.

### Registering a workflow

The chip next to the workflow's name at the top of the editor window shows whether the workflow is registered on this computer:

| Chip                                                     | Meaning                                                                                                                                                                        |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Register**                                             | The workflow is not registered.                                                                                                                                                |
| **Registered · all users**, **· for me**, **· for NAME** | The workflow is registered for these users, and the registered copy is up to date. **· all users except NAME** shows the excluded users. Several scopes are joined with **+**. |
| **Registered (Shortcut) · …**                            | The workflow has only [desktop shortcuts](#desktop-shortcuts).                                                                                                                 |
| **Registered · out of date**                             | The registered copy was exported before your latest saved changes. For shortcuts, it reads **Registered (Shortcut) · out of date**.                                            |
| **Registration unclear**                                 | Another workflow has the same ID, for example because a workflow folder was copied outside the app. Use **Create a copy** instead.                                             |

Hover over the chip to see each registration and its file. Click the chip to open the **Register workflow** window.

![Registration chip](/images/vendor/workflow_automation/automation_app/registration_chip.png)
> **Figure:** The registration chip of a workflow.

The **Register workflow** window has three tabs: **This computer** (the default), **Remote session** (see [Remote sessions](#remote-sessions)), and **Network computers** (see [Registering on network computers](#registering-on-network-computers)). The chips at the top summarize the workflow's trigger, its [signature](#workflow-signing), and where it is set up.

To register the workflow on this computer:

1. Under **How it starts**, select one or both of the following:
   - **When its trigger fires**: the workflow runs when its trigger condition is met. For the Accesskey-driven triggers, the card also shows **started by Accesskey**. If the workflow has no trigger condition, this option is unavailable; click **Set a trigger** to set one.
   - **From a desktop shortcut**: the workflow runs when you double-click its shortcut (see [Desktop shortcuts](#desktop-shortcuts)).
2. Under **Who it runs for**, select:
   - **Me** (the default): only your Windows account.
   - **Another user**: one Windows account. Type its **User name**.
   - **Everyone**: every user on this computer. Optionally, type the Windows user names to leave out under **Except these users**, separated by commas. The workflow does not run while one of these users is signed in.
3. Under **Where to save the workflow file**, click **Browse…** and choose where to save the exported `.json` file. The runner reads the workflow from this file, so keep the file there: if it is moved or deleted, the trigger stops working. This step appears only when **When its trigger fires** is selected.
4. Click the button at the bottom right, for example **Register for me**. It reads **Create shortcut …** when only the shortcut is selected, and **Set up …** when both are.

Unsaved changes are saved before the workflow is registered. If you have set up a [signing certificate](#workflow-signing), the exported file is signed.

> **Note**: Registering for yourself needs no administrator rights. Registering for another user or for everyone, or registering a workflow with an Accesskey-driven trigger, needs an administrator: Windows shows a prompt to approve it, unless the Workflow Editor already runs as an administrator.
>
> **Note**: Issues that prevent registering are shown in red below the steps, for example when this computer's signature policy refuses the workflow, or, with **When its trigger fires** selected, when a [chained workflows](#chained-workflows) design is set on this computer. Warnings are shown in yellow.
>
> **Note**: For the Accesskey-driven triggers, register a workflow either for everyone or for individual users, not both. While a user has their own workflow on a trigger, Accesskey does not start the workflow set for everyone on the same trigger, so other users may get nothing.

#### Keeping registrations up to date

The **Set up now** list at the bottom of the window shows where the workflow is registered: on this computer, in the open remote sessions, and, once the **Network computers** tab has checked them, on the computers in its list. Each entry shows who the workflow runs for, and whether it is **Up to date** or **Out of date**.

- **Update**: export the workflow again over the registered copy. Shown only for copies that are out of date.
- **Unregister**: remove the registration. On this computer, the file stays where it is.

A registered copy is not changed when you edit the workflow. To keep the copies on this computer current automatically, select **Update the copies here when I save the workflow**.

> **Note**: Chained workflows designs cannot be registered from the Workflow Editor. Use [`automationcli chained set`](#registering-a-chained-workflows-design) instead.

![Register workflow](/images/vendor/workflow_automation/automation_app/register_workflow.png)
> **Figure:** Registering a workflow on this computer.

#### Registering on network computers

The **Network computers** tab registers the workflow on other computers over PowerShell Remoting (WinRM), with your own Windows account. Before you use it:

- PowerShell Remoting must be enabled on the target computers. Click **How to enable PowerShell Remoting?** in the tab, or see [Deploying with PowerShell Remoting](../deploy_workflow_automation/#deploying-with-powershell-remoting) (steps 1 and 2).
- The Workflow Runner must be installed on the target computers. For the Accesskey-driven triggers, IDmelon Accesskey must be installed there too.
- Your Windows account must be an administrator on the target computers.

To register the workflow on network computers:

1. Under **Computers**, type a computer name, an IP address, or a range (for example `192.168.1.20-40`) and click **Add**. To add many computers at once, click **Import…** and choose a CSV or text file with one computer per line, in the first column. Up to 500 computers can be added at a time.
2. Each computer is checked, and its status is shown next to it, for example **Ready** with the Workflow Runner version, or **PowerShell remoting isn't set up**. For problems that can be fixed with a few commands, click **How to fix**, then **Copy commands**. Run the commands, then click **Check again**.
3. Select the computers to register the workflow on.
4. Under **How it starts**, select **When its trigger fires**, **From a desktop shortcut**, or both, as on the **This computer** tab.
5. Under **Who it runs for**, select **A specific user** and type the **User name**, or select **Everyone** and optionally list the users to leave out under **Except these users**.
6. Click **Register on selected**. The button reads **Create shortcut on selected** when only the shortcut is selected, and **Set up on selected** when both are.

The workflow is copied to `C:\ProgramData\IDmelon\Workflow Automation\Workflows` on each computer (or to `…\Workflows\Users\NAME` for a specific user) and registered there. For the Accesskey-driven triggers, it is set in Accesskey there as well. If registering fails on a computer, the change is undone on that computer.

To remove the workflow from computers, select them and click **Unregister from selected**.

> **Note**: The list of computers is saved, so it is still there the next time you open the tab. **Remove selected** removes computers from the list only; nothing changes on the computers.
>
> **Note**: If a computer accepts only signed workflows, install your signing certificate there from the **Signing certificate** section of the tab. The section appears once you have [set up your signing certificate](#setting-up-your-signing-certificate). See [Trusting a certificate on other computers](#trusting-a-certificate-on-other-computers).

![Registering on network computers](/images/vendor/workflow_automation/automation_app/register_network_computers.png)
> **Figure:** Registering a workflow on network computers.

### Desktop shortcuts

A desktop shortcut runs a workflow when the user double-clicks it, whatever the workflow's trigger condition. The workflow is run by the Workflow Runner, just like a triggered workflow, so the Workflow Runner must be installed.

To create a desktop shortcut:

1. In the workflows list, hover over the workflow and click its shortcut icon (**Create a desktop shortcut that runs this workflow**), or select **Create shortcut** from its **More** (⋮) or right-click menu.
2. In the **Create shortcut** window, choose where to create it: **This computer**, **Remote session** (choose the **Session**), or **Network computers** (type the **Computer** name or IP address; the same [prerequisites](#registering-on-network-computers) apply).
3. Under **On whose desktop**, select:
   - **Me**: your desktop. Only you can run it. On the **Remote session** tab, this option reads **The session's user**. The **Network computers** tab does not have it.
   - **Another user** (**A specific user** on the **Network computers** tab): that user's desktop. Type the **User name**. The user must have signed in to the computer at least once.
   - **Everyone**: the Public desktop, so every user sees it. Optionally list the users to leave out under **Except these users**.
4. Click **Create shortcut for …**. If a shortcut already exists there, the button reads **Create again for …**.

A **Shortcut created** message confirms where the shortcut was created. You can also create a shortcut from the [Register workflow](#registering-a-workflow) window by selecting **From a desktop shortcut**.

The shortcut is named after the workflow. Behind it, a copy of the workflow is registered with the trigger condition **None**, so only the shortcut starts it. The workflow in the Workflow Editor keeps its own trigger condition.

> **Note**: Creating a shortcut for yourself needs no administrator rights. Creating one for another user or for everyone needs an administrator (Windows shows a prompt to approve it).
>
> **Note**: The **Already created** list in the **Create shortcut** window shows the shortcuts of the workflow on this computer. When one is **Out of date**, click **Update** to export the workflow again over its copy. Click **Remove** to delete the shortcut and unregister its copy.
>
> **Note**: Opening a shortcut stops a workflow that is already running in the same session. If a workflow is running in another session on the computer, the shortcut does not start and shows a message instead.
>
> **Note**: Shortcuts keep working while a [chained workflows](#chained-workflows) design is set, and the computer's [signature policy](#workflow-signing) applies to them.
>
> **Note**: When a shortcut cannot run its workflow, it shows a message titled **IDmelon Workflow Automation** with the reason, for example when the Workflow Runner service is not running. The shortcut's log is `C:\ProgramData\IDmelon\Workflow Automation\Logs\workflow_shortcut_logs.log`.

![Create shortcut](/images/vendor/workflow_automation/automation_app/create_shortcut.png)
> **Figure:** Creating a desktop shortcut for a workflow.

### While a workflow is running

When the runner starts a workflow, an animated spinner appears in the Windows notification area, with a **Workflow is running** message above it and the workflow's name in its menu. To end the run before it finishes, click **Stop** on the message, or right-click the spinner and select **Stop workflow**.

The message closes on its own after a few seconds. While the pointer is over it, it stays open.

When the run ends, the spinner is replaced for a few seconds by a green check mark and a **Workflow completed** message, or a red cross and a **Workflow failed** message, before the icon disappears.

> **Note**: The spinner appears only when a user is signed in with a desktop available. Stopping a workflow this way is not treated as a failure of the workflow.
>
> **Note**: In a [chained workflows](#chained-workflows) design, stopping a workflow this way stops the whole chain. The **On Failure** connections are not followed, because the stop is a user decision rather than a workflow failure.

![Workflow running indicator](/images/vendor/workflow_automation/automation_app/workflow_running_indicator_1.png)
![Workflow completed indicator](/images/vendor/workflow_automation/automation_app/workflow_running_indicator_2.png)
> **Figure:** The workflow indicator while the workflow runs, and when it finishes.

### Registering workflows with automationcli

`automationcli` is a command-line tool, installed with Workflow Automation and available on the system `PATH`, that registers exported workflows to run on their [trigger condition](#trigger-condition). It is what the [Register workflow](#registering-a-workflow) window uses behind the scenes, and it is useful in deployment scripts.

Changes that affect other users (registering for all users or for another user, `--exclude`, and `--accesskey`) must be **run as an administrator**. A standard user can register and remove their own workflows with `--user "THEIR_OWN_NAME"` without administrator rights, as long as the Workflow Runner service is running.

| Command                                                         | Description                                                                                                               |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `automationcli workflows add --path "PATH.json" [OPTIONS]`      | Register a workflow. Without `--user`, it applies to all users. See the options below.                                    |
| `automationcli workflows remove [--path "PATH.json"] [OPTIONS]` | Remove a registered workflow. Without `--path`, it lists the registered workflows so you can choose one to remove.        |
| `automationcli workflows list [--json]`                         | List the registered workflows with their user scope, excluded users, and trigger condition. `--json` prints them as JSON. |
| `automationcli workflows reset`                                 | Clear the list of registered workflows.                                                                                   |
| `automationcli workflows refresh`                               | Make the runner re-read every registered workflow and re-arm its trigger, without changing the registration.              |

Options of `workflows add` and `workflows remove`:

| Option                  | Used with   | Description                                                                                                                                                                                                                                                    |
| ----------------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--user "NAME"`         | add, remove | Scope the workflow to one Windows user.                                                                                                                                                                                                                        |
| `--exclude "NAME,NAME"` | add         | Register for all users except the ones listed. The workflow does not run while one of them is signed in. `--exclude ""` clears the list; leaving the option out keeps the current list. Cannot be combined with `--user`.                                      |
| `--accesskey TRIGGER`   | add, remove | Also set (or remove) the workflow in Accesskey for an Accesskey-driven trigger: `onSecurityKeyPresence`, `onTransparentUnlock`, or `onTransparentLock`. Requires administrator rights and IDmelon Accesskey. If Accesskey refuses, the registration is undone. |
| `--copy`                | add         | Copy the file into `C:\ProgramData\IDmelon\Workflow Automation\Workflows` (or `…\Workflows\Users\NAME` with `--user`) first, and register the copy.                                                                                                            |
| `--shortcut`            | add         | Register a workflow exported for a [desktop shortcut](#desktop-shortcuts) (trigger condition **None**), and put the shortcut on the user's desktop, or on the Public desktop for all users. Removing the workflow removes the shortcut.                        |
| `--delete-file`         | remove      | Also delete the workflow file, if it is in the workflows folder above and no one else has it registered.                                                                                                                                                       |

Example:

```bash
automationcli workflows add --path "C:\ProgramData\IDmelon\Workflow Automation\Workflows\documentation_sample.json"
```

To register a card-tap workflow for every user except two, and set it in Accesskey in the same step:

```bash
automationcli workflows add --path "C:\ProgramData\IDmelon\Workflow Automation\Workflows\documentation_sample.json" --exclude "bob,carol" --accesskey onSecurityKeyPresence
```

> **Note**: The runner watches for the **Application launch**, **Screen unlock**, **Screen lock**, **User logon**, and **Window appear** triggers directly. The **Security key presence (card tap)**, **Transparent unlock**, and **Transparent lock** triggers are driven by Accesskey, so register these workflows with `--accesskey` (or see [Configuring Accesskey](#configuring-accesskey)).
>
> **Note**: A workflow whose trigger condition is **None** can be registered only as a desktop shortcut (with `--shortcut`).
>
> **Note**: `workflows add` checks the workflow's signature against this computer's signature policy, and refuses a workflow the policy does not accept. See [Workflow signing](#workflow-signing).
>
> **Note**: For a **Window appear** workflow, `automationcli workflows list` also shows the window criteria the workflow watches for, its matching timeout, and its execution limit.
>
> **Note**: Use `refresh` after you export a workflow over one that is already registered. The runner does not watch the workflow files themselves, so it keeps using the trigger condition it read last until you refresh it. The reload takes about a second, and it also re-reads a registered [chained workflows](#chained-workflows) design.

### Registering a chained workflows design

Use the `chained` commands to choose which [chained workflows](#chained-workflows) design the runner executes.

| Command                                                                                    | Description                                                                                                                                                                  |
| ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `automationcli chained set --path "DESIGN.idcwf" [--user "NAME" \| --exclude "NAME,NAME"]` | Set the design to run. Use `--user` to scope it to a specific Windows user, or `--exclude` to apply it to all users except the ones listed; omit both to apply to all users. |
| `automationcli chained remove [--user "NAME"]`                                             | Remove the design set for a user. Without `--user`, it removes the design when only one is set; when several are set, use `--user` or `chained reset`.                       |
| `automationcli chained reset`                                                              | Remove all registered designs.                                                                                                                                               |
| `automationcli chained show`                                                               | Show the designs that are currently set.                                                                                                                                     |

Example:

```bash
automationcli chained set --path "C:\ProgramData\IDmelon\Workflow Automation\workflows\sample.idcwf"
```

> **Note**: A design cannot be set while workflows are registered individually ([desktop shortcuts](#desktop-shortcuts) excepted). Remove them first, for example with `automationcli workflows reset`. While a design is set, `workflows add` is refused. An all-users design cannot be combined with per-user designs.
>
> **Note**: As with `workflows`, a standard user can set and remove a design for their own user without administrator rights.
>
> **Note**: `chained set` checks the signatures of the design and of every workflow in it against this computer's signature policy. See [Workflow signing](#workflow-signing).

### Running automationcli in a remote session

Add `--remote` to any `workflows`, `chained`, or `service` command to run it on the computer of an open VDI session instead of this computer, through the IDmelon VDI Bridge. When more than one session is open, add `--session ID` (or the session's host) to choose one. For example:

```bash
automationcli workflows list --remote
```

With `workflows add --remote`, the workflow file is copied into the session computer's workflows folder and registered there. Read-only commands such as `list` can be run by anyone. Other changes need an administrator in the session, except a user's changes to their own workflows: a Windows prompt appears in the session, and the command waits up to three minutes for an administrator there to approve it. See [Remote sessions](#remote-sessions).

> **Note**: With `--remote`, the `--accesskey`, `--copy`, `--shortcut`, and `--delete-file` options are not passed on, and `--user` takes the user name without a domain.
>
> **Note**: The `signing` commands act on this computer only and cannot be run with `--remote`.

### Managing the Workflow Runner service

Use the `service` commands to control the **IDmelon Workflow Runner** service, for example after changing a registration. These commands must be run as an administrator.

| Command                         | Description                          |
| ------------------------------- | ------------------------------------ |
| `automationcli service start`   | Start the Workflow Runner service.   |
| `automationcli service stop`    | Stop the Workflow Runner service.    |
| `automationcli service restart` | Restart the Workflow Runner service. |

### Configuring Accesskey

The **Security key presence (card tap)**, **Transparent unlock**, and **Transparent lock** triggers are driven by Accesskey. The [Register workflow](#registering-a-workflow) window and `automationcli workflows add --accesskey` set the workflow in Accesskey for you. You can also do it yourself with `accesskeycli`, as described below.

1. Export the desired workflow from the Workflow Editor.

2. In PowerShell, run the command that matches the workflow's trigger condition to activate the automation.

   For the **Security key presence (card tap)** trigger:

   ```bash
   accesskeycli workflow-automation -s -t automation-app --action execute --workflow-path "PATH_TO_WORKFLOW_FILE"
   ```

   For the **Transparent unlock** trigger, add the `--trigger-condition onTransparentUnlock` option:

   ```bash
   accesskeycli workflow-automation -s -t automation-app --action execute --workflow-path "PATH_TO_WORKFLOW_FILE" --trigger-condition onTransparentUnlock
   ```

   For the **Transparent lock** trigger, add the `--trigger-condition onTransparentLock` option:

   ```bash
   accesskeycli workflow-automation -s -t automation-app --action execute --workflow-path "PATH_TO_WORKFLOW_FILE" --trigger-condition onTransparentLock
   ```

   > To disable the automation, enter the following command in PowerShell, for example for the **Security key presence (card tap)** trigger:
   >
   > ```bash
   > accesskeycli workflow-automation -r --trigger-condition onSecurityKeyPresence
   > ```
   >
   > For the **Transparent unlock** or **Transparent lock** trigger, use `onTransparentUnlock` or `onTransparentLock` instead. Add `-x NAME` to remove only the workflow set for that Windows user. Without `--trigger-condition`, every workflow set in Accesskey is removed, for all triggers and users.

> **Note**: Run these commands as an administrator. The Workflow Runner checks the workflow's signature against this computer's [signature policy](#workflow-signing). A refused workflow is not registered and does not run when its trigger fires; `accesskeycli` does not report this. The reason is logged in `C:\ProgramData\IDmelon\Workflow Automation\Logs\service_logs.log` and, at each refused run, in `runner_cli_logs.log`.

## Workflow signing

Workflow signing protects the workflows that the Workflow Runner runs. When you export a workflow with a signing certificate set up, the file is signed with your certificate. Every computer that runs the workflow then checks the signature, so it can tell:

- whether the workflow was changed after it was signed, and
- who signed it, so the computer runs only workflows from people it trusts.

Each computer decides which workflows it accepts with its **signature policy**.

The following files are signed:

- Workflows exported as `.json` for the Workflow Runner, including the files written when you [register a workflow](#registering-a-workflow) or [create a desktop shortcut](#desktop-shortcuts).
- [Chained workflows](#chained-workflows) designs (`.idcwf`): the design and every workflow in it are signed when you save it.

`.idwf` packages, which are only for importing into the Workflow Editor, are not signed.

To open the signing settings, click the **Settings** (gear) icon in the workflows list, open the **Security** tab, and click **Manage signing** in the **Workflow signing** card. The **Workflow signing** window has three sections: **Your signing certificate**, **This computer**, and **Existing files**.

![Workflow signing](/images/vendor/workflow_automation/automation_app/workflow_signing.png)
> **Figure:** The Workflow signing window.

### Setting up your signing certificate

The **Your signing certificate** section sets the certificate that signs the workflows you export. It needs no administrator rights.

- To create a certificate, click **Create a certificate...** and enter a **Name**. The name is shown wherever your workflows are checked, so use your name or your team's. The certificate is self-signed and valid for 10 years.
- To use a certificate your organization gave you, click **Import from a file (.pfx)...**, choose the file, and enter its password. The certificate must be a code-signing certificate that includes its private key.
- To use a code-signing certificate that is already in your Windows certificate store, choose it from the drop-down.

Once a certificate is chosen, the workflows you export and the designs you save are signed with it. To stop signing, choose **Don't sign the workflows I export**.

The other buttons of the section:

- **Export for other computers (.cer)...**: saves the public part of your certificate, which cannot sign anything. Give this file to the administrators of the computers that should run your workflows.
- **Back up with its private key (.pfx)...**: saves the certificate with its private key, protected by a password, so you can sign from another computer or restore it later. Keep this file and its password safe: anyone who has both can sign workflows as you.

> **Note**: If your certificate expires or is removed, the workflows you export are no longer signed. A workflow signed while the certificate was valid stays valid after the certificate expires.

### Trusting certificates and choosing the signature policy

The **This computer** section sets which workflows the Workflow Runner on this computer runs. Only an administrator can change it: Windows shows a prompt to approve each change.

**Signature policy** sets what the runner accepts:

| Signature policy | What runs on this computer                                                                                                                                                                              |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Off**          | Signatures are not checked.                                                                                                                                                                             |
| **Warn**         | The default. Unsigned workflows, and workflows signed by a certificate this computer does not trust, still run, with a warning in the log. A signed workflow that was changed after signing never runs. |
| **Require**      | Only workflows signed by a certificate this computer trusts run or can be registered.                                                                                                                   |

Choose the policy and click **Apply**.

**Trusted certificates** lists the certificates whose workflows this computer trusts:

- **Trust my certificate**: trust your own signing certificate, so the workflows you sign run on this computer.
- **Add a certificate (.cer)...**: trust someone else's certificate, for example a colleague's or your organization's. Before you confirm, compare the thumbprint shown with the one its owner gives you.
- **Remove**: stop trusting the selected certificate.

> **Warning**: Before you set the policy to **Require**, trust the certificates of everyone whose workflows run on this computer. With **Require** and no trusted certificate, no workflow runs.
>
> **Note**: When Group Policy sets the signature policy on a computer, the policy cannot be changed in the app or with `automationcli`. Administrators can set it with the `Policy` string value (`REG_SZ`: `Off`, `Warn`, or `Require`) under `HKLM\SOFTWARE\Policies\IDmelon\Workflow Automation\Signing`, for example with a Group Policy Preferences registry item.
>
> **Note**: Trusted certificates are kept in a dedicated certificate store of the computer (`IDmelonWorkflowSigners`), separate from the Windows trusted publishers. Trusting a certificate there grants nothing else on the computer.

### Signing and checking existing files

The **Existing files** section works on files you already have:

- **Sign files...**: sign workflows (`.json`) and chained designs (`.idcwf`) that you exported before you set up signing.
- **Check a file...**: see who signed a file, when, and whether this computer runs it under its current signature policy.

### Trusting a certificate on other computers

Every computer that runs your workflows with the **Require** policy must trust your certificate. Use any of these methods:

- **Manually**: export your certificate (**Export for other computers (.cer)...**). On each computer, an administrator adds it with **Add a certificate (.cer)...**, or runs `automationcli signing trust --cert "FILE.cer"`.
- **From the Register workflow window**: on the **Network computers** tab, open the **Signing certificate** section and click **Install on computers…**, then choose the computers. Click **Other certificate…** to install someone else's certificate. The same [prerequisites](#registering-on-network-computers) as for registering apply.
- **With your deployment tools**: add the certificate to the `IDmelonWorkflowSigners` store of the local computer with a script, Group Policy preferences, or Intune. See [Trusting a certificate with Group Policy](#trusting-a-certificate-with-group-policy).

Only the public part of the certificate is installed; it cannot sign anything.

![Install a signing certificate on network computers](/images/vendor/workflow_automation/automation_app/install_signing_certificate.png)
> **Figure:** Installing a signing certificate on network computers.

#### Trusting a certificate with Group Policy

In an Active Directory domain, you can trust a certificate on many computers at once with a Group Policy preferences registry item. Each trusted certificate is stored in the registry under `HKLM\SOFTWARE\Microsoft\SystemCertificates\IDmelonWorkflowSigners\Certificates`, in a key named after the certificate's thumbprint, with the certificate itself in the key's `Blob` value.

1. On a computer where the certificate is already trusted, open PowerShell and list the thumbprints of the trusted certificates:

   ```bash
   Get-ChildItem 'HKLM:\SOFTWARE\Microsoft\SystemCertificates\IDmelonWorkflowSigners\Certificates' | Select-Object PSChildName
   ```

2. Copy the certificate's `Blob` value to the clipboard as hex, replacing `THUMBPRINT` with the thumbprint from step 1:

   ```bash
   (Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\SystemCertificates\IDmelonWorkflowSigners\Certificates\THUMBPRINT').Blob.ForEach({ $_.ToString('x2') }) -join '' | Set-Clipboard
   ```

3. In **Group Policy Management**, create a GPO and link it to the organizational unit (OU) that holds the target computers.
4. Right-click the GPO, select **Edit**, and go to **Computer Configuration > Preferences > Windows Settings > Registry**.
5. Right-click **Registry** and select **New > Registry Item**.
6. Fill in the item:
   - **Action**: Update
   - **Hive**: HKEY_LOCAL_MACHINE
   - **Key Path**: `SOFTWARE\Microsoft\SystemCertificates\IDmelonWorkflowSigners\Certificates\THUMBPRINT`
   - **Value name**: `Blob`
   - **Value type**: REG_BINARY
   - **Value data**: paste the hex value from step 2.
7. Click **OK** and close the editor.

![Creating a registry item in a GPO](/images/vendor/workflow_automation/automation_app/gpo_new_registry_item.png)
> **Figure:** Creating a registry item in the GPO.

![Registry item properties](/images/vendor/workflow_automation/automation_app/gpo_registry_item_properties.png)
> **Figure:** The registry item that trusts the certificate.

The certificate is trusted on the target computers at the next Group Policy refresh. To apply it at once, run `gpupdate /force` on a computer. To check the result, run `automationcli signing status` there: the certificate is listed under **Trusted certificates**.

![Checking the trusted certificates](/images/vendor/workflow_automation/automation_app/gpo_signing_status.png)
> **Figure:** The certificate trusted on a target computer.

<!-- -->

> **Tip**: To try the GPO on one computer first, open its **Scope** tab, remove **Authenticated Users** under **Security Filtering**, and add the test computer instead. On the **Delegation** tab, make sure **Authenticated Users** keeps the **Read** permission.
>
> **Note**: The item is applied again at every Group Policy refresh, so a certificate removed on a computer is trusted again. To stop trusting the certificate, change the item's **Action** to **Delete**.
>
> **Note**: If workflows were refused on a computer before the certificate arrived, run `automationcli workflows refresh` there so the Workflow Runner checks them again.
>
> **Note**: The same GPO can also set the [signature policy](#trusting-certificates-and-choosing-the-signature-policy) with a registry item for the `Policy` value. Set the policy to **Require** only after the certificate is trusted on the computers.

### Signing commands

| Command                                                   | Description                                                                          |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `automationcli signing status [--json]`                   | Show the signature policy, the trusted certificates, and your signing certificate.   |
| `automationcli signing policy --set off\|warn\|require`   | Set the signature policy of this computer (administrator). Without `--set`, show it. |
| `automationcli signing trust --cert "FILE.cer"`           | Trust a certificate (administrator).                                                 |
| `automationcli signing trust --path "SIGNED.json"`        | Trust the certificate that signed this workflow or design (administrator).           |
| `automationcli signing untrust --thumbprint "HEX"`        | Stop trusting a certificate (administrator).                                         |
| `automationcli signing verify --path "FILE"`              | Show who signed a workflow or design, and whether this computer runs it.             |
| `automationcli signing sign --path "FILE" [--out "FILE"]` | Sign a workflow or design with your signing certificate.                             |

Example of preparing a computer that runs only signed workflows:

```bash
automationcli signing trust --cert "C:\Temp\workflow_author.cer"
automationcli signing policy --set require
```

## Remote sessions

Workflow Automation can capture and run UI elements inside VDI sessions (Citrix, VMware Horizon, or Remote Desktop) that are opened from your computer. This needs:

- The **IDmelon VDI Bridge** on your computer.
- The **IDmelon VDI Session** app inside the session.
- The **Workflow Runner** inside the session.

The VDI Bridge and the VDI Session app can be installed with the Workflow Automation setup.

### Installing the Workflow Runner in a session

Open **Settings** > **General** > **Remote sessions**. The card lists the sessions connected from this computer, and whether the Workflow Runner is installed in them. Click **Sync** to refresh the list. To install or update the runner in a session, click **Install Workflow Runner** (or **Update Workflow Runner**) and choose the Workflow Automation `Setup.exe`. The setup is copied into the session and installed silently. Only setups signed by IDmelon are accepted.

![Remote sessions settings](/images/vendor/workflow_automation/automation_app/remote_sessions_settings.png)
> **Figure:** The Remote sessions card in Settings.

### Capturing UI elements in a session

In the editor window, click the arrow next to **Add UI element** and select **Add from remote session**. If several sessions are open, choose the session and click **Capture**. Capture the elements in the session the same way as on your computer (see [UI Element Picker](#ui-element-picker)). The captured elements are marked **From a remote session** in the UI Elements pane.

### Running and exporting a workflow with remote elements

When a remote session is open and you click **Run**, you are asked where the workflow should run:

- **On this computer**: the whole workflow runs on this computer.
- **In the remote session**: the whole workflow runs in the session.
- **On both, by element**: actions on UI elements captured in the session run in the session, and all other actions run on this computer. This option is available only when the workflow has UI elements captured in a remote session.

Choose the session to run in under **Remote session**, then click **Run**.

When you export a workflow that has UI elements captured in a session, you are asked how the Workflow Runner should treat them:

- **Only in a remote session**: the runner sends the actions on these elements to the session opened from its computer. The workflow fails if no such session is open, or if more than one is open.
- **On the computer that runs it**: the elements are treated as ordinary elements of the computer that runs the workflow.

To register a workflow or create a shortcut inside a session, use the **Remote session** tab of the [Register workflow](#registering-a-workflow) or [Create shortcut](#desktop-shortcuts) window, or [`automationcli … --remote`](#running-automationcli-in-a-remote-session).

> **Note**: [Wait for first UI element](#wait-for-first-ui-element) cannot wait for elements of a remote session while the rest of the workflow runs on this computer. Run the whole workflow in the remote session instead.

![Run in a remote session](/images/vendor/workflow_automation/automation_app/run_remote_session.png)
> **Figure:** Choosing where to run a workflow when a remote session is open.

## Uninstalling Workflow Automation

When you uninstall Workflow Automation, your personal data (workflows and application settings) is **kept by default**.

If you also want to remove this data, select the **Delete my workflows and application settings** option in the uninstaller before continuing. When this option is selected, your saved workflows and settings are permanently deleted along with the application.

> **Note**: Removing user data cannot be undone. If you might reinstall later and want to keep your workflows, leave this option unchecked or export your workflows as `.idwf` files first.
