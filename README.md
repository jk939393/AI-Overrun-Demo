# AI Overrun — BUILD 2.1 Windows demo

Play as maintenance robot Pip in an in-development, open-world city sandbox. Explore on foot, take a vehicle, test the crash physics, and try the three-uplink mission. The demo is free.

**[Play Weaver Run in your browser](https://ai-overrun-living-city.jk939393.chatgpt.site/?src=github&lite=1&challenge=weaver)** · A 60 m driving challenge in the separate Living City prototype. No install required.

## Download

**[Download BUILD 2.1 for Windows (986 MiB)](https://github.com/jk939393/AI-Overrun-Demo/releases/download/v2.1-demo/AI-Overrun-BUILD-2.1-Full-District-dba2396.zip)**

[View release notes and files](https://github.com/jk939393/AI-Overrun-Demo/releases/tag/v2.1-demo).

If the GitHub download is unavailable, [get the same Windows ZIP from the official download page](https://ai-overrun-demo-download.jk939393.chatgpt.site/?src=github).



You can also use [itch.io](https://jk9393.itch.io/ai-overrun), [Game Jolt](https://gamejolt.com/games/ai-overrun/1125475), or the [official game site](https://ai-overrun-game.jk939393.chatgpt.site/).

Release ZIP: 1,034,125,017 bytes (about 986 MiB). SHA-256: `A23FAFB757B7CC8D1569584BC40ABDD92C82F97F3BE1D0AB4676E27F7AD7F85D`.

[Watch Windows BUILD 2.1 gameplay](https://ai-overrun-game.jk939393.chatgpt.site/press?src=github#windows-demo-footage) (12 seconds, silent). The clip shows Pip on foot and behind the wheel in Full District.

## Try it in your browser

[Play Living City](https://ai-overrun-living-city.jk939393.chatgpt.site/?src=github) is the earlier free browser prototype. Use a keyboard and mouse on a computer. BUILD 2.1 Full District is the Windows download above.

Smaller textures load by default. On desktop, [play Living City with full textures](https://ai-overrun-living-city.jk939393.chatgpt.site/?src=github&lite=0).

[Try Weaver Run](https://ai-overrun-living-city.jk939393.chatgpt.site/?src=github&lite=1&challenge=weaver). Take the blue spider walker 60 meters through Neon Harbor and keep at least half its hull. Start at the crosswalk, go right with **D** or **Right Arrow**, press **E** to board, and use **W** or **Up Arrow** to drive.

Choose **Begin Overrun**. Use **WASD** to move or drive, the **mouse** to look, **E** to enter or exit a vehicle, and **Esc** to pause. [Watch the 10-second spider walker gameplay clip](https://ai-overrun-demo-download.jk939393.chatgpt.site/living-city-preview?src=github).

On a touch-only device with WebGL 2, [try the experimental touch controls](https://ai-overrun-living-city.jk939393.chatgpt.site/?src=github&touch=1). [Watch nine seconds of touch gameplay](https://ai-overrun-game.jk939393.chatgpt.site/press?src=github#touch-gameplay), captured in Chrome device emulation.

## Install

[Guía de instalación en español](https://ai-overrun-demo-download.jk939393.chatgpt.site/es?src=github) · [Instalação e controles em português](https://ai-overrun-game.jk939393.chatgpt.site/demo-windows-pt-br?src=github).

On a 64-bit Windows PC, allow about 2.5 GB for the ZIP and extracted game. Right-click the downloaded ZIP, choose **Extract All**, and run `AIOverrun.exe` inside `AI Overrun - Full District BUILD 2.1`. Keep the extracted `AIOverrun` and `Engine` folders beside the launcher. The minimum CPU, GPU, RAM, and Windows version have not yet been validated.

If Windows reports a missing `MSVCP140.dll`, `VCRUNTIME140.dll`, or `VCRUNTIME140_1.dll`, install or repair the [Microsoft Visual C++ v14 Redistributable (x64)](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/). Then reopen `AIOverrun.exe`.

[Report whether BUILD 2.1 opened](https://ai-overrun-demo-download.jk939393.chatgpt.site/?src=github#windows-help). This optional setup report takes one click.

## Controls

- On foot: WASD move, mouse look, E enter a nearby vehicle.
- Driving: W accelerate, S brake or reverse, A/D steer, Space handbrake, E exit.
- H or V changes camera. F1 opens the full in-game controls overlay.

## Content and development status

This is a work-in-progress demo. It contains graphic violence, blood and gore, including violence against civilians. Some code, sounds, and district wall/storefront textures were created with AI assistance. The [itch.io page](https://jk9393.itch.io/ai-overrun) carries the current gameplay description and disclosures.

This repository is a download mirror and information page; it does not contain the game's source code.


## Scoop install preview

If you already use Scoop on 64-bit Windows, this [preview manifest](ai-overrun-demo.json) uses the same BUILD 2.1 release ZIP and checks its SHA-256:

```powershell
scoop install https://raw.githubusercontent.com/jk939393/AI-Overrun-Demo/main/ai-overrun-demo.json
```

Open **AI Overrun Demo** from the Start menu. The Windows runtime guidance under [Install](#install) also applies here. Verified with Scoop 0.6.0 on Windows using the cached, checksum-matched release ZIP. The game launched from the Start menu shortcut target. Run `scoop uninstall ai-overrun-demo` to remove the game and its shortcut.


## Embed the Windows demo

For articles and roundups, use the official itch.io widget to link readers to the free Windows BUILD 2.1 download.

```html
<iframe title="AI Overrun BUILD 2.1 on itch.io" src="https://itch.io/embed/5503615" width="552" height="167" style="max-width:100%;border:0" loading="lazy"></iframe>
```

Sites without iframe support can link to the [itch.io listing](https://jk9393.itch.io/ai-overrun). For in-browser play, link to the [separate Living City prototype](https://ai-overrun-living-city.jk939393.chatgpt.site/).
