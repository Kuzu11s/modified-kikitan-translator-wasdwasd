<h1 align="center">kikitan - wasdwasd edition</h1>

<p align="center">
  <strong>Learn languages in VRChat and practice Japanese while watching videos.</strong><br>
  Follow both sides of a conversation, hear a phrase again, or turn subtitles into word hints.
</p>

<p align="center">
  <a href="https://github.com/Kuzu11s/modified-kikitan-translator-wasdwasd/releases/latest/download/kikitan-wasdwasd-edition-Setup.exe"><strong>Download for Windows x64</strong></a>
  &nbsp; · &nbsp; <a href="https://github.com/Kuzu11s/modified-kikitan-translator-wasdwasd/releases/latest">Release notes</a>
  &nbsp; · &nbsp; <a href="#get-started">Setup</a>
  &nbsp; · &nbsp; <a href="#keyboard-controls">Shortcuts</a>
  &nbsp; · &nbsp; <a href="#credits-and-licenses">Credits</a>
</p>

![Japanese listening mode showing tomodachi, umi, mita and aoi over a moonlit landscape, with the six spoken words in order below](docs/japanese-listening.png)

**Try reading the scene.** *Tomodachi* means “friend”, *aoi* means “blue”, *umi* means “sea” and *mita* means “saw”. Can you put the sentence together?

<details>
<summary>Show the English meaning</summary>

**友達と青い海を見た。** — I saw the blue sea with a friend.

Here, **と** (*to*) means “with” and **を** (*o*) marks what the speaker saw.

</details>

*The v2.3.0 screenshots use sample dialogue. The F3 overlay is shown over an original illustration. Japanese word hints use [JMdict](#credits-and-licenses).*

## New in v2.3.1

**Hide familiar words in F3.** Press **Ctrl+F3**, click a word you know, then press **Ctrl+F3** again to return to the video. Undo with **Ctrl+Shift+F3** while marking. Your list stays on your computer. The optional full sentence stays intact.

**Keep words on screen while the video is paused.** In Settings → Anime · F3, enable **Keep hints on video pause or silence**. Space in the player window and pauses in speech hold hints until speech returns. Use **Shift+↑** for a manual freeze. The overlay also recovers after switching back to the player.

**Practice favorites alongside saved audio.** Press **Shift+F** on a finished bottom card. Open **F2** to review its English meaning, pronunciation and original text. Press **Shift+F1** to create or replay its voice clip.

![F2 favorite with an English meaning, Japanese kana, romaji and the bottom card controls](docs/favorites.jpg)

## Follow both sides of a conversation

| Your side panel · paused | Your friend's bottom panel · live |
| --- | --- |
| ![Paused side card with I read a book every night, hiragana, romaji, word matches and F1 read aloud](docs/side-card.jpg) | ![Live bottom card with What books do you like, hiragana, romaji and the Shift F save shortcut](docs/bottom-card.jpg) |
| Press **↑** to hold your sentence and **F1** to hear it. The crossed-out speech bubble means chatbox sharing is off. | Your friend's replies keep coming. Press **Shift + ↑** to pause this panel independently or **Shift + F** to save a finished card. |

Look for **book** and **books** in blue. The same color follows **ほん** (*hon*) across both cards, even when the word moves. You can customize the colors, use local matching without a key, or switch colors off.

- **Two-way captions.** With English and Japanese selected, a Japanese reply comes with its English meaning. If someone speaks English, the bottom card shows how to say it in Japanese. Live drafts become shorter cards you can browse.
- **Reading guides.** Follow Mandarin with tone-marked pinyin, Japanese with hiragana and optional rōmaji, or Korean and Russian with Latin readings beside Hangul and Cyrillic. Adjust each panel's size and opacity separately.
- **Easy mode.** Pair English with Chinese, Japanese, Arabic (Modern Standard Arabic / Fuṣḥā), Korean, Russian, Spanish, Turkish, Brazilian Portuguese, Swedish or German. Choose **Casual**, **Friendly polite** or **Formal** where supported.

## Updating Kikitan

Kikitan checks GitHub Releases at startup for a newer stable version. Click **Update to...** and confirm the download to open Setup.

![Update button above the installed version](docs/updater.png)

*Example using a simulated v2.3.2 update.*

## Get started

<img align="right" width="43%" alt="English to Japanese translation with Desktop Capture enabled and the VRChat chatbox switched off" src="docs/translator.png">

1. Download **kikitan-wasdwasd-edition-Setup.exe** from [Releases](https://github.com/Kuzu11s/modified-kikitan-translator-wasdwasd/releases/latest). GitHub lists its SHA-256 digest under **Assets**.
2. Close Kikitan and choose an installation folder. To update, select the existing folder. Install [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) if needed.
3. Pick your microphone and languages. Choose a provider under **Settings → Services**. Gemini users can [get a key in Google AI Studio](https://aistudio.google.com/app/api-keys).
4. Enable **Desktop Capture** for the bottom panel. Press **Start** to translate.

<br clear="right">

**You decide what goes into VRChat.** Your learning panels are local. To share translations, enable OSC in VRChat and use the speech bubble beside History. Red means off, green means on and amber means sharing is paused while muted. Pausing a card alone leaves chatbox sharing unchanged. You can send the usual written script, split long messages or keep the chatbox off.

To uninstall, close the app and run `Uninstall.cmd` in the installation folder. It keeps your personal data.

## Listen again with F1 and F2

<img align="right" width="48%" alt="F2 Chinese practice card with the English meaning, pinyin, MOSS local voice label and replay controls" src="docs/practice.jpg">

Pause your side panel and press **F1**. Kikitan checks for an existing clip first. In **F2**, browse saved clips for your selected language, read the meaning and replay the line as often as you like.

**F2** opens both decks. The side deck contains saved clips for your target language. Bottom favorites can include several languages and work before you create any audio. Use **Shift + ↑ / ↓** to filter them.

<br clear="right">

| Local speech · Voice & F2 | Japanese listening · Anime · F3 |
| --- | --- |
| ![Voice settings with local-first playback, MOSS installation and optional GPU acceleration](docs/voice-settings.png) | ![Anime settings with independent noun, verb, adjective and context panels, word limits and duration](docs/word-panels.png) |
| **Settings → Voice & F2** lets you install MOSS, choose a voice and open your saved clips. | **Settings → Anime · F3** lets you choose which words appear, how many you see and how long they stay. |

**Local speech with MOSS-TTS-Nano.** The optional pack downloads about 780 MB and needs around 1.3 GB of space. **Automatic** tries MOSS first for supported languages after checking for a saved clip. Local speech uses no Gemini tokens. New MOSS clips save to F2. If MOSS is unavailable, Automatic can use a configured Gemini key or an installed Windows voice.

### Choose local voices by language

In **Settings → Voice & F2**, install the packs you want. Pick a speaker or **Random shuffle** for each language. Select **Use default** to return to your usual provider. MOSS has 18 presets and its own shuffle for other languages.

| Language | Local engine | Speakers | Optional download |
| --- | --- | --- | ---: |
| Japanese | Chibi TTS | Mio and Yamato | About 12 MB with the matching Node runtime, otherwise 105 MB |
| Modern Standard Arabic (Fusha) | Tiny Voca Arabic v2.1 | Eight voices across four styles | 144 MB |
| Mandarin Chinese | Tiny Voca ZH | Two voices | 205 MB |

**Ctrl + F1** previews a paused side card or F2 side clip without saving it. Preview uses the selected local language pack or MOSS. F1 replays previously saved audio first. Chinese uses a CPU version of PyTorch and can take several seconds to start. Local synthesis needs no API key. Model downloads require internet access. Speech is synthetic and can mispronounce words.

For MOSS, CPU is the default. **Prefer GPU for MOSS** enables DirectML acceleration, which may affect game performance.

## Learn Japanese with F3

Enable **Desktop Capture**, focus your player, browser or VRChat and press **F3**. In video mode, point at the subtitles and press **Shift + F3** to cover them. Start with all hints visible and hide a category as you get more comfortable.

- **Word panels** lets you assign one to six words to each floating row and the subtitle box. Try nouns, verbs, adjectives and extra context. Words stay in place for one to five seconds. **Inside first** starts near the middle.
- **Position & size** lets you move and resize panels or individual word boxes. Choose **Subtitle** to set background opacity from 0% to 100% while keeping text visible.
- **Listening** lets you choose Japanese or rōmaji, toggle kana and the spoken line, and adjust subtitle timing separately from the floating hints.

F3 keeps up to 300 cards in memory and clears them when you leave the mode. **F2** and **F3** switch directly between modes. Both pause regular translation and chatbox output. Exit the active mode to restore the previous running or stopped state.

## Keyboard controls

| Keys | Action |
| --- | --- |
| **↑ / ↓** | Pause or resume your side panel. |
| **← / →** | Browse older or newer side cards. |
| **Shift + arrows** | Use those same controls for the bottom panel or F3 hints. |
| **Shift + F** | Save a finished bottom card as a favorite. |
| **F1** | Read the paused side card aloud or replay an F2 clip. If a Windows voice takes over, press **F1** again within three seconds to save it. Arrow keys cancel the save. |
| **F2** | Open or close practice. Browse with **← / →**. Press **Delete** and confirm to remove a card and its clip. |
| **Shift + ← / →** in F2 | Browse bottom favorites. Shift + ↑ / ↓ changes the language filter. |
| **Shift + F1** in F2 | Create or replay a bottom clip. Repeat within three seconds to save a Windows fallback. |
| **Ctrl + F1** | Preview a local side voice without saving. |
| **Ctrl + F3** | Start or finish marking known hints with the mouse on desktop. Ctrl + Shift + F3 undoes the last mark. |
| **F3** | Enter or leave Japanese listening mode. |
| **Shift + F3** | Center the video subtitle box at your pointer. |

## Privacy and sharing

Desktop capture, VRChat chatbox sharing and extra OSC output start off. Recognition, translation and cloud voices may send audio or text to your provider and use its quota. F3 uses the selected app's audio. Browser tabs can share that audio, so mute unrelated tabs. Translations, readings and word matches can be inaccurate.

When a bottom favorite lacks English, F2 can send that displayed card to your selected translator. This may use its quota. F3 history is temporary. Only words explicitly marked as known persist in the local vocabulary list.

Session logs clear on normal exit and at the next start. Keys, settings, favorites and saved clips stay in your local `Data` folder. **Share the original installer only.** Keep your used installation and personal files private.

## Credits and licenses

This unofficial community edition builds on [Kikitan Translator v2.0.2 by YusufOzmen01](https://github.com/YusufOzmen01/kikitan-translator). The original project provides speech recognition, translation and VRChat integration. This edition adds learning panels, pronunciation guides, matching word colors, saved practice clips and Japanese listening mode. It is independent of the original developer and VRChat.

- **Software** · [MIT license](LICENSE.md). Original Kikitan software © 2024 SergioMarquina. The wasdwasd edition is by [Kuzu11s](https://github.com/Kuzu11s), with [OpenAI Codex](https://github.com/codex) as AI development co-author.
- **Japanese word hints** · [JMdict](https://www.edrdg.org/wiki/JMdict-EDICT_Dictionary_Project.html), © Electronic Dictionary Research and Development Group ([EDRDG](https://www.edrdg.org/edrdg/licence.html)). We adapted the Japanese and English data via [jmdict-simplified](https://github.com/scriptin/jmdict-simplified), filtering readings, shortening glosses and grouping entries by grammatical role. The embedded word list stays under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). See [dictionary credits and updates](docs/JMdict.md#dictionary-credits-and-updates) and the installer’s `Notices/Japanese` folder.
- **Optional speech pack** · [MOSS-TTS-Nano](https://github.com/OpenMOSS/MOSS-TTS-Nano) by OpenMOSS, including [MOSS-TTS-Nano-100M-ONNX](https://huggingface.co/OpenMOSS-Team/MOSS-TTS-Nano-100M-ONNX) and [MOSS-Audio-Tokenizer-Nano-ONNX](https://huggingface.co/OpenMOSS-Team/MOSS-Audio-Tokenizer-Nano-ONNX), under the [Apache License 2.0](https://github.com/OpenMOSS/MOSS-TTS-Nano/blob/main/LICENSE).
- **Additional local voice packs** · The following three models and Chibi runtime use [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0). See the installer’s `Notices/LocalVoices.md` and the downloaded packs for accompanying notices.
- Japanese — Simulacra, Inc. [chibi-tts](https://github.com/simulacra-inc/chibi-tts), [Chibi TTS weights](https://huggingface.co/simulacra-inc/chibi-tts), [chibi-yomi reading model and dictionary](https://huggingface.co/simulacra-inc/chibi-yomi) and [chibi-runtime](https://github.com/simulacra-inc/chibi-runtime) 0.6.0. Mio and Yamato are synthetic voices. The original implementation builds on tiny-voca by Muhammed Nazeem. Runtime includes its LICENSE. [Node.js](https://nodejs.org/) 24.22.1 and component terms are in NODE-LICENSE.txt.
- Modern Standard Arabic — oddadmix [tiny-voca-arabic-v2.1](https://huggingface.co/oddadmix/tiny-voca-arabic-v2.1), [Arabic frontend](https://huggingface.co/spaces/oddadmix/tiny-voca-arabic-v2/tree/main), [CATT](https://github.com/abjadai/catt) by Abjad AI for diacritization. See LICENSE and catt_tashkeel/LICENSE.
- Mandarin Chinese — blue-buff [tiny-voca-zh](https://github.com/blue-buff/tiny-voca-zh). See LICENSE and NOTICE.md. The project used Qwen3-TTS-12Hz-1.7B as a training teacher. The teacher weights are not included.
- The two Tiny Voca adaptations build on [tiny-voca by Muhammed Nazeem](https://github.com/n4ze3m/tiny-voca). Thank you to the original developers and language contributors.
- **Local word matching** · A quantized version of [cstr/awesome-align-onnx](https://huggingface.co/cstr/awesome-align-onnx) and Chinese word frequencies from [Jieba](https://github.com/fxsjy/jieba).

This repository distributes an unsigned Windows build. The MIT license covers the application code. Bundled data, models and third-party components keep their own licenses. See the included notices, WordAlignment, IpaDic and runtime files for details and NMeCab sources. No endorsement is implied.
