<p align="center">
  <img src="vista-previa.png" alt="WyzShorts: from a long video to a vertical Short, in minutes" width="760">
</p>

# WyzShorts

English | [Español](README.md)

![Version](https://img.shields.io/github/v/release/costafabriciojair/wyzshorts?label=version&color=e41b1b)
![Windows 10 or later](https://img.shields.io/badge/Windows-10%20or%20later-e41b1b)
![Free](https://img.shields.io/badge/price-free-e41b1b)

A free Windows program that turns long videos from YouTube, X, or your PC into **vertical Shorts** ready to upload: vertical crop, word-by-word subtitles, AI voice, on-screen text, thumbnails, and publishing text. Everything is processed on your computer, with no accounts and no watermark.

> **Note:** the app interface and the texts it generates are currently in **Spanish**. Subtitles are translated into Spanish. The tutorial videos are also in Spanish.

**[Download for Windows](https://github.com/costafabriciojair/wyzshorts/releases/latest/download/WyzShorts_Setup.exe)** | [Website](https://costafabriciojair.github.io/wyzshorts/) | [All versions](https://github.com/costafabriciojair/wyzshorts/releases)

Video tutorials (in Spanish): [How to create your first short](https://youtu.be/MdcdTqlOW7w) | [How to activate the Pro plan](https://youtu.be/6zZ3GDwFaYw)

## Features

- **Three ways to load videos:** YouTube links, X links, or files from your computer, with a preview before you start.
- **Vertical 1080×1920 format:** the clip is centered over a blurred background or shown almost full screen, with the part of the video you want to keep.
- **Word-by-word subtitles:** two styles (animated yellow text, or a black box with white letters that covers the original subtitles), with Spanish translation and an editor to fix phrases.
- **Free AI voices:** a list of voices with a sample of about 10 seconds to listen to before choosing.
- **On-screen text:** an opening hook, a final question to drive comments, and an optional extra text at the second you choose, with a choice of animations.
- **Optional music:** pick a song from your `musica` folder and the second where it starts.
- **Thumbnails with different designs:** typography and composition change, not just the frame. You pick the frame by hand.
- **Publishing package:** titles, description, hashtags, and pinned comment, each with a Copy button.
- **Original clip credit** when you load a video from an X link.
- **No watermark** and no logos on your videos.
- **Each short in its own output folder.** Drafts are temporary and only what you choose to save is kept.
- **Tabbed interface:** Create, Voices and texts, Thumbnails, Result, AI Assistant, and Pro Plan.
- **AI Assistant (Pro plan):** write a change in your own words, like "cut it 2 seconds earlier," and the assistant proposes it for you to approve. It needs Ollama installed on your PC.
- **Helpful notices:** it tells you when there is a new version and when your Pro plan is about to expire, and it has a button to copy the error log if something fails.

## Installation

1. Download `WyzShorts_Setup.exe` from [Releases](https://github.com/costafabriciojair/wyzshorts/releases/latest) or from the [website](https://costafabriciojair.github.io/wyzshorts/).
2. Run it. It installs only for your user, in `%LOCALAPPDATA%\WyzShorts`, and does not ask for administrator permissions.
3. When it finishes, open WyzShorts from the shortcut. The first time, it shows a welcome screen.

The installer is not signed with a code-signing certificate, so Windows SmartScreen may show a blue warning. To continue: **More info → Run anyway**. Some antivirus programs may also flag it by mistake.

**Requirements:** Windows 10 or later and internet access. You do not need to install Python or ffmpeg: the installer includes everything. The first time, the program downloads voice and transcription models and fonts, so it takes a little longer.

## Free plan and Pro plan

| | Free | Pro |
|---|---|---|
| All creation features | Yes | Yes |
| No watermark | Yes | Yes |
| Short ad before saving | Yes (once per short) | No |
| AI Assistant | No | Yes |
| Price | Free | US$ 2 per month or US$ 15 per year |

**How to get your Pro key:**

1. Pay for the plan on the [website](https://costafabriciojair.github.io/wyzshorts/index-en.html#planes) with PayPal or Mercado Pago.
2. In the app, open **Plan Pro** and click **Copiar** (Copy) on your PC code.
3. Email `wyzshorts24@gmail.com` with the payment receipt and that code.
4. I reply with your key. Paste it in **Plan Pro** and click **Activar** (Activate).

Each key is issued for a single computer and has an expiration date. It does not renew automatically: when it expires, the app goes back to the free plan and you can request a new key.

## How it works

1. **Downloads** the video with [yt-dlp](https://github.com/yt-dlp/yt-dlp), or uses the file you uploaded.
2. **Transcribes** the audio with [faster-whisper](https://github.com/SYSTRAN/faster-whisper) and translates the subtitles into Spanish with deep-translator.
3. **Generates the voice** with [Kokoro](https://github.com/thewh1teagle/kokoro-onnx) or the online voices of [edge-tts](https://github.com/rany2/edge-tts).
4. **Builds the vertical short** with [ffmpeg](https://ffmpeg.org/): crop, subtitles, on-screen text, voice, and music.
5. **Creates the thumbnails** with Pillow and NumPy, and writes the publishing package.

The interface is a local page (Flask, on `127.0.0.1`) shown in a Windows window with pywebview. It is not reachable from other computers.

## Privacy and security

- **No accounts.** Your videos, shorts, and thumbnails are processed on your PC and are not uploaded to any server of the author.
- **Internet connections made by the program:**
  - Downloading the videos from the links you paste.
  - Online voices and subtitle translation (the texts that are read or translated are sent to third-party services).
  - The first time, downloading models, fonts, and components; and on startup, updating yt-dlp and edge-tts.
  - Asking GitHub whether a new version exists (at most every 6 hours).
  - On the free plan, showing the ad page.
- **Free-plan ads:** before saving, a page hosted on GitHub Pages opens with a banner from the Adsterra network. WyzShorts does not control those ads or their cookies. The Pro plan does not show them.
- **What it writes to your computer,** inside the installation folder: your settings and recent texts (`memoria.json`), the error log (`registro.txt`), your Pro key (`licencia.json`), and a mark that you saw the welcome screen (`bienvenida.ok`), plus the output, drafts, models, and music folders. From the app you can delete what it remembers.
- **Signed Pro keys.** The app verifies the digital signature of your key offline, using a public key included in the app. The private key is never in the app.
- **PC code.** A short identifier calculated with a hash from a Windows value. It does not reveal your name or your files and is used only to tie the key to your computer.
- **No administrator, no services.** It installs for your user and does not install drivers or services.
- **Error log:** if something fails, the **Copiar registro de errores** (Copy error log) button on the Result tab copies technical data and folder paths from your PC. You send it only if you want help.

More details in the [privacy policy](https://costafabriciojair.github.io/wyzshorts/privacy-en.html) and the [terms of use](https://costafabriciojair.github.io/wyzshorts/terms-en.html).

## Limits and notices

- Windows only for now. The interface and the texts it generates are in Spanish.
- You are responsible for the videos you load: you need permission to use them and must follow each platform's terms.
- Edge TTS uses an online Microsoft service in an unofficial way: it may change or stop working. Check its conditions before using it in monetized videos.
- Songs you place in the `musica` folder are also your responsibility.
- WyzShorts is an independent tool: it is not affiliated with or endorsed by YouTube, X, Rockstar Games, Take-Two Interactive, or any other company mentioned.
- WyzShorts is not open source. The program is used under the [terms of use](https://costafabriciojair.github.io/wyzshorts/terms-en.html). The third-party components it includes have their own licenses, listed in the `LICENCIAS_Y_AVISOS.txt` file installed with the program.

## Support

- Questions or problems: `wyzshorts24@gmail.com`.
- If it helped you, you can [buy me a coffee](https://cafecito.app/wyzshorts) so I can keep improving it.
