# kikitan - wasdwasd edition

**Practice languages while you play VRChat.** Read what you said, follow a friend's reply, then replay a phrase at your own pace. Only you see your learning panels in VRChat. You decide what goes into the VRChat chatbox.

[**Download for Windows x64**](https://github.com/Kuzu11s/modified-kikitan-translator-wasdwasd/releases/latest) · [Keyboard controls](#keyboard-controls) · [New in v2.3.0](#new-in-v230) · [Credits and licenses](#credits-and-licenses)

This unofficial community edition builds on [Kikitan Translator by YusufOzmen01](https://github.com/YusufOzmen01/kikitan-translator). It is independent of the original developer and VRChat.

## What this edition adds

The original [Kikitan Translator v2.0.2](https://github.com/YusufOzmen01/kikitan-translator/releases/tag/v2.0.2) provides the speech recognition, translation and VRChat integration. This edition adds tools for learning from those conversations.

| Feature | How it helps |
| --- | --- |
| Independent caption cards | Check your own speech on the side and follow other speakers at the bottom. Pause either panel while the other stays live. Adjust their size and opacity separately. |
| Live drafts and history | Follow an early translation while someone speaks. Finished sentences become shorter cards you can browse and save as favorites. |
| Pronunciation guides | Read Mandarin Pinyin with tone marks, Japanese hiragana with optional rōmaji, or Korean Hangul and Russian Cyrillic alongside Latin readings. |
| Matching word colors | See related words in the same color across both languages and their readings. Customize the colors or turn them off. Local matching works without a key. |
| Read aloud and practice | Listen to a paused side card with **F1**. Open **F2** to revisit saved clips and their meanings for the selected language. Existing clips play before a new voice request. |
| Chatbox controls | Keep readings private while sharing the translation in its usual script. Split long messages, pause sharing when muted in VRChat, or turn chatbox output off entirely. |

**Easy mode** pairs English with Chinese, Japanese, Arabic (Modern Standard Arabic / Fuṣḥā), Korean, Russian, Spanish, Turkish, Brazilian Portuguese, Swedish or German. Choose **Casual**, **Friendly polite** or **Formal** where supported. Automatic translations, readings and word matches can be inaccurate.

## Get started

1. Open [Releases](https://github.com/Kuzu11s/modified-kikitan-translator-wasdwasd/releases/latest) and download **kikitan-wasdwasd-edition-Setup.exe** under **Assets**. GitHub lists the SHA-256 digest beside the installer.
2. Close any running copy, run Setup and choose your folder. To update an existing copy, select its installation folder. Install [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) if needed.
3. Choose your microphone and languages, then select a provider in **Settings → Services**. If you use Gemini, add your own [Google AI Studio key](https://aistudio.google.com/app/api-keys). Enable **Desktop Capture** for the bottom panel, then press **Start**.
4. To share translations, enable OSC in VRChat and use the speech bubble beside History. **Red** means off, **green** means on and **amber** means sharing is paused by the mute setting. Pausing a caption alone leaves chatbox sharing unchanged.

To uninstall, close the app and run `Uninstall.cmd` in the installation folder. It keeps your personal data.

## Keyboard controls

| Keys | Action |
| --- | --- |
| **↑ / ↓** | Pause or resume the side panel. |
| **← / →** | Browse older or newer side cards. |
| **Shift + arrows** | Use the same controls on the bottom panel. |
| **Shift + F** | Save a finished bottom card as a favorite. |
| **F1** | Read the paused side card aloud. If a Windows voice takes over, press **F1** again within three seconds to save it. Arrow keys cancel the save. |
| **F2** | Pause live translation and open practice. Browse with **← / →**, replay with **F1**, or use **Delete** and confirm to remove a card and its clip. Press **F2** again to exit. |
| **F3** | Start Japanese listening in the focused player, browser or VRChat. Press again to exit. |
| **Shift + F3** | Center the video subtitle box at your pointer. |

## New in v2.3.0

### F3 · Japanese listening mode

Watch a video in your own player or listen in VRChat. Follow the spoken Japanese in order, with short meanings for individual words. For example, **ぜんぶ** means “all” and **たべた** means “ate”. Try putting the meaning together yourself.

- Enable **Desktop Capture**, focus your player, browser or VRChat and press **F3**. In video mode, point at the subtitles and press **Shift + F3** to position the cover.
- Open **Settings → Anime · F3 → Word panels**. Set a focus and a limit of one to six words for each of the three floating rows and the subtitle box. Try nouns, verbs, adjectives and extra context. Words stay in place for one to five seconds. **Inside first** starts near the middle of the screen.
- In **Position & size**, move and resize panels or individual word boxes. Choose **Subtitle** to change the background opacity from 0% to 100% while keeping the text visible.
- In **Listening**, choose Japanese or rōmaji, toggle kana and the spoken line, and adjust subtitle refresh timing separately from the floating hints.
- Use **Shift + ↑** to freeze a card, **Shift + ← / →** to browse and **Shift + ↓** to resume. F3 keeps up to 300 cards in memory and clears them on exit. F2 and F3 switch directly between modes. Both pause regular translation and chatbox output. Exit the active mode to restore the previous running or stopped state.

### Two-way VRChat captions

With English on the left and Japanese on the right, a Japanese reply comes with its English meaning. If someone speaks English, the bottom card shows how to say it in Japanese. The same layout follows your selected study language.

### Local speech with MOSS-TTS-Nano

Install the optional **OpenMOSS** voice pack under **Settings → Voice & F2** (about 780 MB to download, allow 1.3 GB of space). After checking for a saved clip, **Automatic** tries MOSS first for supported languages. Local voice synthesis uses no Gemini tokens. New clips are saved for F2 practice.

CPU is the default. **Prefer GPU for MOSS** enables DirectML acceleration, which may affect game performance. If MOSS is unavailable, Automatic can use a configured Gemini key or an installed Windows voice.

## Privacy and sharing

- Desktop capture, VRChat chatbox output and additional OSC output start off. Recognition, translation and cloud voices may send audio or text to your provider and use its quota. F3 uses the selected app's audio. Other browser tabs can share that audio, so mute unrelated tabs.
- Session logs clear on normal exit and at the next start. Keys, settings, favorites and saved clips stay in your local `Data` folder. **Share the original installer only.** Keep your used installation and personal files private.

## Credits and licenses

- **Original Kikitan Translator** by [YusufOzmen01](https://github.com/YusufOzmen01/kikitan-translator). Original software © 2024 SergioMarquina, distributed under the [MIT license](LICENSE.md).
- **wasdwasd edition** by [Kuzu11s](https://github.com/Kuzu11s), with [OpenAI Codex](https://github.com/codex) as AI development co-author.
- **MOSS-TTS-Nano** by the [OpenMOSS team](https://github.com/OpenMOSS/MOSS-TTS-Nano). Their [MOSS-TTS-Nano-100M-ONNX](https://huggingface.co/OpenMOSS-Team/MOSS-TTS-Nano-100M-ONNX) model and [MOSS-Audio-Tokenizer-Nano-ONNX](https://huggingface.co/OpenMOSS-Team/MOSS-Audio-Tokenizer-Nano-ONNX) power the optional voice pack under the [Apache License 2.0](https://github.com/OpenMOSS/MOSS-TTS-Nano/blob/main/LICENSE).
- **Japanese word hints** use [JMdict](https://www.edrdg.org/edrdg/licence.html), © Electronic Dictionary Research and Development Group. The English word list was adapted via [jmdict-simplified](https://github.com/scriptin/jmdict-simplified), filtered and grouped by grammatical role. The adapted list is distributed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Local word matching** uses a quantized version of [cstr/awesome-align-onnx](https://huggingface.co/cstr/awesome-align-onnx) and Chinese word frequencies from [Jieba](https://github.com/fxsjy/jieba).

This repository distributes an unsigned community build. Third-party components retain their own licenses. See the included notices, WordAlignment, IpaDic and runtime files for details and NMeCab sources. No endorsement is implied.
