# Life Movie

Life Movie is a Windows desktop app built with Godot. This repository contains the app source under `LifeMovie/`; the portable Windows download is available from [GitHub Releases](https://github.com/kevinruizbolsota-svg/LIFEMOVIE/releases/latest).

Open the [PINSEL ART web editor](https://kevinruizbolsota-svg.github.io/LIFEMOVIE/).

## Download and run

1. Download and extract `LifeMovie-Windows-Portable.zip` from the latest release.
2. Install FFmpeg and make sure `ffmpeg -version` works, or put `ffmpeg.exe` inside the extracted `LifeMovie` folder. FFmpeg is not bundled.
3. Run `Iniciar_Life_Movie.bat`.

The package includes Godot 4.7.2 and portable Python. Camera and microphone capture require Windows to detect the devices.

## Run from source

- Use Windows 10/11 (64-bit) and Godot 4.7.2.
- Open `LifeMovie/project.godot` in Godot and run the project.
- To build the portable package, run `powershell -ExecutionPolicy Bypass -File .\LifeMovie\package_windows.ps1`.

The package builder downloads official Godot and Python runtimes, verifies their checksums, and writes the ZIP under `LifeMovie/dist/`. FFmpeg must be installed separately.
