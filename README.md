# How to install bigFS in VS Code

Install VS Code, then add bigFS from the Extensions view. The yellow frame in each screenshot marks what to click. If VS Code or its Marketplace is blocked in your country, see the [workaround](#workaround-vs-code-blocked-in-your-country) at the end.

[![Video walkthrough: click to open the full video](images/walkthrough.gif)](bigfs-install-guide.mp4)

*Click the animation to open the full video (38 s).*

## VS Code

Go to [code.visualstudio.com/download](https://code.visualstudio.com/download), click the button for your system and run the downloaded installer with the default options. On macOS, drag Visual Studio Code into Applications instead.

![The Windows download button marked](images/02-click-windows.jpg)

## bigFS

1. Click **Extensions** in the left bar (Ctrl+Shift+X).

   ![The Extensions icon marked](images/05-extensions.jpg)

2. Type `bigFS` into the search box.

   ![The search box with bigFS typed in](images/06-search.jpg)

3. Click **bigFS** by **max-bronner**.

   ![The bigFS result marked](images/07-result.jpg)

4. Click **Install**.

   ![The Install button marked](images/08-install.jpg)

5. Click the new bigFS icon in the left bar.

   ![The bigFS icon marked](images/09-bigfs-icon.jpg)

6. Click **Open Folder** and choose your mod folder. Then press **Ctrl+Shift+P**, run **bigFS: Find Game Installs…** and pick your game. Your mod's and the game's archives now show in **BIG Archives**.

   ![The Open Folder button marked](images/10-open-folder.jpg)

## Useful shortcuts

| Shortcut | What it does |
| --- | --- |
| Ctrl+Shift+P | Run any command, e.g. everything starting with `bigFS:` |
| Ctrl+P | Open a file in your folder by name |
| Ctrl+Alt+P | Open a file inside the BIG archives by name |
| Ctrl+click or F12 | Go to the definition of the name under the cursor |
| Ctrl+hover | Preview the definition without leaving the file |
| Shift+F12 | List every reference to a name |
| Alt+F12 | Peek the definition inline |
| F2 | Rename a name everywhere it's used |
| Alt+Left | Jump back to where you were |
| Ctrl+Shift+O | Jump to a block in the current INI file |
| Ctrl+Shift+M | Show all problems (unknown fields, missing references) |
| Ctrl+Shift+F | Search in loose files; for text inside archives use **Search in Archives** |
| Ctrl+B | Show or hide the side bar |

On macOS, use Cmd instead of Ctrl.

**Which definition Ctrl+click opens:** a `#define` macro comes first, then INI definitions; a string label with no definition opens its game text. When several files define the same name, bigFS lists them in the game's load order. The copy the game actually uses comes first: loose files before archives, archives in name order (`___mymod.big` before `INI.big`), your mod before the game, ROTWK before BFME II. Copies that another file replaces are left out, and files the game never loads come last. Ctrl+click on a definition itself lists its references.

## FAQ

**Does bigFS change my game files?**
No. The archives that came with the game are read-only. Your own archives can be edited wherever they are.

**bigFS doesn't find my game.**
Run **bigFS: Find Game Installs…** from Ctrl+Shift+P. If that finds nothing, set `bigfs.baseGameFolder` (ROTWK) and `bigfs.underlyingGameFolder` (BFME II) in the settings.

**bigFS does nothing in my folder.**
bigFS only runs in trusted folders. If VS Code shows *Restricted Mode*, click it and trust the folder.

**I can't save an archive in the game folder.**
Windows makes Program Files read-only. Click **Allow Changes…** on the error, run VS Code as administrator, or keep your mod elsewhere and start the game with `-mod`.

**Which games does bigFS support?**
The Battle for Middle-earth, The Battle for Middle-earth II and The Rise of the Witch-king. bigFS ships no game content, so you need your own installation.

**Can I use bigFS in German?**
Yes. bigFS follows VS Code's display language and comes in English and German.

**How do I update bigFS?**
VS Code updates it automatically. If you installed it from a .vsix, install the newer .vsix the same way.

## Workaround: VS Code blocked in your country

Download `bigfs-<version>.vsix` from the [bigFS releases](https://github.com/max-bronner/bigFS-vscode/releases). In Extensions, click **···**, choose **Install from VSIX…** and pick the file. If you can't download VS Code itself, [VSCodium](https://vscodium.com) is the same editor and installs the .vsix the same way.

![Install from VSIX marked](images/11-install-from-vsix.jpg)
