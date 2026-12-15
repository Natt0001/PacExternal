<div align="center">

<img src=".github/readme/logo.png" alt="PacExternal logo" width="104">

# PacExternal

**Customizable visuals and assistance for Roblox.**

Windows x64 &nbsp; · &nbsp; English and French

<a href="https://github.com/Natt0001/PacExternal/releases/download/setup-1.0.0/PacExternal-Setup.exe"><img src=".github/readme/download-en.svg" alt="Download for Windows" width="280" height="56"></a>

[Features](#features) &nbsp; · &nbsp; [Games](#games) &nbsp; · &nbsp; [Installation](#getting-started) &nbsp; · &nbsp; [Help](#quick-help) &nbsp; · &nbsp; [Français](README.md)

</div>

<br>

![PacExternal interface with sample display settings](.github/readme/interface-en.png)

<p align="center"><sub>Each game's main controls, together on a dedicated dashboard. Settings shown are examples.</sub></p>

## Features

<table>
<tr>
<td width="50%" valign="top"><strong>Customizable visuals</strong><p>Choose which boxes, names and tracers to display, along with their colors.</p></td>
<td width="50%" valign="top"><strong>Adjustable assistance</strong><p>Set the target, radius, speed and activation mode from the interface.</p></td>
</tr>
<tr>
<td width="50%" valign="top"><strong>Your own shortcuts</strong><p>Assign keys to the main controls and switch options while using the application.</p></td>
<td width="50%" valign="top"><strong>Saved configurations</strong><p>Keep your preferences between sessions. Import or export configurations when needed.</p></td>
</tr>
<tr>
<td width="50%" valign="top"><strong>Notification area</strong><p>Minimize the window and restore it from its icon or with your shortcut.</p></td>
<td width="50%" valign="top"><strong>Roblox profiles and Universal beta</strong><p>Choose the options suited to your game or try the generic mode in another Roblox game.</p></td>
</tr>
<tr>
<td width="50%" valign="top"><strong>Permanent whitelist</strong><p>Save recognized accounts to always exclude them from visuals and assistance.</p></td>
<td width="50%" valign="top"><strong>Beta prediction</strong><p>Enable movement prediction and adjust its strength to suit your preferences.</p></td>
</tr>
</table>

<details>
<summary>Blade Ball · beta</summary>

Enable parry assistance and choose its shortcut. Ball tracking shows its direction, distance and box, including an off-screen indicator.

**Adaptive** mode, enabled by default, adjusts anticipation to ball speed and average ping. **Manual** mode lets you set anticipation from **0 to 190 ms**. The profile shows average ping and its tier.

**Low overhead mode** reduces PacExternal’s workload during play.

Enable **Automatically charge my SOF** to charge your ability and resume parrying after its release. Normal parry keeps a single input for each incoming ball.

The optional **beta Macro / Clash** has its own customizable shortcut, **XButton1** by default. Choose **Hold** or **Toggle**, then enter a requested rate from **1 to 1,000 inputs/s**. The macro repeats F without enabling AP and also works during your SOF, regardless of ball distance or target. Normal parry, if enabled, resumes when it stops. Actual throughput depends on Windows and the game; game cooldowns still apply. High rates may reduce FPS.

The **floating status** shows AP, macro and SOF charge states with their shortcuts. Drag it to move it; its position is saved and it remains visible when the main window is minimized. **Exclude status from capture** is enabled by default; check the result in your sharing application.

Debug tracking includes an **AP trigger ring**, anchored at your character’s feet. Its radius follows the assistance threshold; it does not show a server-guaranteed parry range.

Enable **Lag Ball** in Blade Ball settings. **Smooth Ball is not supported.**

Set the **starting minimum distance** from **0 to 100 studs**. The zone then grows automatically with approach speed. At 0, a slow ball must reach inside your character. This setting is optional: automatic anticipation remains the default.

Misses can still occur at very high speed and close to an opponent.

![Blade Ball profile and minimum distance](.github/readme/blade-en.png)

</details>

<details>
<summary>Movement speed · beta</summary>

Add a bonus of **0 to 200 studs/s** to the game's speed under **Character**, or directly on the Basketball Zero dashboard, then select **Apply**. For example, a base of 20 and a bonus of 30 give a speed of 50. Zero adds no bonus.

The bonus reapplies if the game resets the speed. **Stop and restore** or **F12** restores the base speed. Compatibility depends on the game and character.

![Movement speed settings](.github/readme/local-en.png)

**Basketball Zero** also includes custom dribbling: enable it, set the amplification from **×1 to ×4**, then apply. ×1 keeps the normal move; you can then adjust the setting live. The resulting distance depends on movement and obstacles.

</details>

<details>
<summary>View shortcuts and preferences</summary>

<br>

<table>
<tr><th>Shortcuts</th><th>Preferences</th></tr>
<tr>
<td width="50%"><img src=".github/readme/keys-en.png" alt="Shortcut customization screen"></td>
<td width="50%"><img src=".github/readme/config-en.png" alt="Language and window preferences"></td>
</tr>
</table>

</details>

## Games

RIVALS, Arsenal, BLITZ FPS, Revolver Arena, Hypershot, One Tap, Pixel Arena, KILLSTREAK, Phantom Forces, One Shot, BloxStrike, BRM5, Basketball Zero and Blade Ball.

Teams follow the selected profile and game mode. One Tap, Pixel Arena and One Shot are free for all. In RIVALS, teammates identified from the scoreboard are remembered until you change servers.

| Profile | Compatibility |
| :--- | :--- |
| **Blade Ball · beta** | Adaptive or Manual parry, independent macro, floating status and trigger ring. Misses remain possible during very fast exchanges. |
| **Basketball Zero** | Movement speed bonus and custom dribble amplification from ×1 to ×4. |
| **BloxStrike** | Bomb Defusal: players, bots and automatic teams. Boxes and tracking are limited to visible opponents. |
| **BRM5** | PvP Sandbox: automatic teams with the game's teammate markers enabled. Other modes are not supported. |
| **Universal · beta** | Standard Roblox players and teams. Compatibility varies by game; bots and custom systems are not guaranteed. Prefer the dedicated profile when available. |

Account names and account-based whitelisting are unavailable in Phantom Forces and BRM5.

## Getting started

1. **[Download the Windows installer](https://github.com/Natt0001/PacExternal/releases/download/setup-1.0.0/PacExternal-Setup.exe).**
2. Run the file, then open PacExternal using the shortcut created on your desktop.
3. Select your game and its window, then click **Start**.

Adjust the visuals, assistance and shortcuts to suit your preferences.

## Controls

Customize your keys in the **Shortcuts** tab. **F12** immediately stops assistance and local effects.

<details>
<summary>Default shortcuts</summary>

| Control | Shortcut |
| :--- | :--- |
| Show or hide the ESP | **F6** |
| Toggle player boxes | **F7** |
| Toggle tracers | **F8** |
| Toggle head boxes | **F9** |
| Scan RIVALS teammates from the scoreboard | **F10** |
| Hide or restore the application | **Ctrl + Shift + Insert** |
| Stop assistance immediately | **F12** |

</details>

## Quick help

<details>
<summary>When should I use Universal beta?</summary>

Try **Universal · beta** if your Roblox game has no dedicated profile. It recognizes standard characters and teams; support depends on the game. When a team cannot be recognized, assistance waits while **Ignore teammates** is enabled. In free for all, you can turn this filter off after checking.

</details>

<details>
<summary>How do I remember my teammates in RIVALS?</summary>

Enable **Ignore teammates**, hold **Tab**, then press **F10**. Once the scan is confirmed, teammates stay remembered after respawns and players joining or leaving. Changing servers resets this group; your whitelist stays saved.

</details>

<details>
<summary>How do I update PacExternal?</summary>

Quit the application completely, then open it again. Updates are checked at startup and your preferences are preserved. If the window is minimized, choose **Quit** from its notification icon.

</details>

<details>
<summary>How do I restore a hidden window?</summary>

Press **Ctrl + Shift + Insert**, or click the PacExternal icon in the notification area. You can change the key binding in **Shortcuts**.

</details>

<details>
<summary>How do I change the language?</summary>

Open **Configuration → Language**, select English or French, then restart PacExternal.

</details>

<br>

<div align="center">

**[Download PacExternal](https://github.com/Natt0001/PacExternal/releases/download/setup-1.0.0/PacExternal-Setup.exe)** &nbsp; · &nbsp; [Release notes](https://github.com/Natt0001/PacExternal/releases) &nbsp; · &nbsp; [Discord](https://discord.gg/3fU73mZpqg)

</div>
