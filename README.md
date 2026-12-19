# Handy Smart Dictation

A setup guide and prompt for smart voice dictation in any app, built on [Handy](https://github.com/cjpais/Handy) and [Groq](https://groq.com).

Handy transcribes speech on the computer. A language model on Groq then removes filler and backtracking:

> "Um, let's meet Thursday, actually no, Friday at 3" → "Let's meet Friday at 3."

Plain transcription is unlimited. Smart editing is free for about 100 uses per day (see [Usage limits](#usage-limits)).

Tested with Handy 0.10.3 on macOS 15. Windows is untested, so shortcuts, menus, and defaults may differ.

## Shortcuts

| Mode | Mac | Windows |
|---|---|---|
| Smart edit | Option+Space | Ctrl+Space |
| Plain transcription | Option+Shift+Space | Ctrl+Shift+Space |

Hold to talk and release to finish, or tap to start and tap again to stop. Escape cancels.

## Setup

### 1. Install Handy

Mac:

```bash
brew install --cask handy
```

Windows:

```powershell
winget install cjpais.Handy
```

Open Handy, allow microphone access (and Accessibility on Mac), and download a speech model. Parakeet Unified EN 0.6B works well for English.

### 2. Create a Groq API key

Create a key at [console.groq.com/keys](https://console.groq.com/keys). If sign-in fails in Chrome, try another browser.

Store the key only in Handy or a password manager, and use a separate key for each computer.

### 3. Turn on smart editing

1. In **Advanced**, turn on **Experimental Features**, then **Post Processing**.
2. In **Post Process**, set the provider to **Groq**, paste the API key, and choose the model `openai/gpt-oss-20b`.
3. Click **Create New Prompt**, name it "AI prompt", and paste in the contents of [ai-prompt.txt](ai-prompt.txt). Keep `${output}` unchanged, since Handy replaces it with the transcribed text.
4. Click **Create Prompt** and make sure it is selected.

### 4. Set the shortcuts

Handy's default shortcuts are the reverse of the table above. To swap them without a conflict:

1. **General** > **Transcribe Shortcut**: set a temporary shortcut, such as Control+Option+Space (Mac) or Ctrl+Alt+Space (Windows).
2. **Post Process** > **Post-Processing Hotkey**: set the smart edit shortcut.
3. **General** > **Transcribe Shortcut**: set the plain transcription shortcut.

Handy may record which side a key is on. If only the left or right key works, record the shortcut again with the other one.

### 5. Optional settings

| Page | Setting | Value | Default |
|---|---|---|---|
| General | Audio Feedback | On | Off |
| General | Volume | 15% | 100% |
| Advanced | Start Hidden | On | Off |
| Advanced | Launch on Startup | On | Off |

### 6. Test

Use the smart edit shortcut:

| Say | Expected result |
|---|---|
| "Um, let's meet Thursday, actually no, Friday at 3" | Let's meet Friday at 3. |
| "I actually liked the movie" | I actually liked the movie. |
| "Send it to Jake, I mean Sarah, and copy Mike" | Send it to Sarah and copy Mike. |
| "What's the capital of France?" | The question itself, not an answer |

Repeat these after changing the prompt or model.

## Setup with an AI assistant

A coding assistant can guide the setup from this README. It should:

- Install Handy, then walk through the in-app steps one at a time.
- Never ask for the API key in chat or open Handy's `settings_store.json`, which contains it.
- Provide the contents of `ai-prompt.txt` unchanged.
- Finish with the test phrases.

## Usage limits

| Mode | Runs on | Limit |
|---|---|---|
| Plain transcription | The computer | Unlimited and free |
| Smart edit | The computer, then Groq | About 100 uses per day on Groq's free plan |

Free plan limits for `openai/gpt-oss-20b`, as listed on December 18, 2026:

| Limit | Amount |
|---|---|
| Requests per minute | 10 |
| Requests per day | 100 |
| Tokens per minute | 8,000 |
| Tokens per day | 200,000 |

- Each smart edit normally uses one request, whatever its length. A very long dictation can reach the per-minute token limit.
- When a limit is reached, Handy types the unedited text. The free plan does not charge for going over.
- Limits apply to the whole Groq account, so all computers and API keys share them.
- For more use, Groq's paid plan charges by usage and supports [spend limits](https://console.groq.com/docs/spend-limits). Handy can also use another provider or a local model.

Limits can change. Check [account limits](https://console.groq.com/settings/limits), [usage](https://console.groq.com/dashboard/usage), and [published limits](https://console.groq.com/docs/rate-limits) for current numbers.

## Privacy

Audio stays on the computer. Smart edit sends the transcribed text to Groq, which does not keep it by default but may log it for up to 30 days to investigate errors or abuse. See [Groq's data policy](https://console.groq.com/docs/your-data). Plain transcription sends nothing to Groq.

## Troubleshooting

| Problem | Fix |
|---|---|
| Smart edit returns unedited text | Check the API key, model, selected prompt, and Groq limits |
| Model no longer available | Refresh the model list in Post Process and choose another |
| Shortcut does nothing on Mac | Check System Settings > Privacy & Security > Accessibility, then reopen Handy |
| Text does not paste on Windows | Handy cannot paste into apps running as administrator |
| API key exposed | Delete it in Groq and create a new one |

## Credits

See [CREDITS.md](CREDITS.md).

## License

[MIT](LICENSE). Handy itself is a separate project with its own license: see [CREDITS.md](CREDITS.md).
