# Privacy

AgentsSpace runs entirely on your Mac. It has no server of its own, no accounts and **no
telemetry**: nothing about you or your use of the app is sent to the developer.

The app's server listens on `127.0.0.1` only. Your data — the database, logs, backups, working
copies of projects — stays in `~/Library/Application Support/agents-workplace/` and in your
projects' folders.

## Every network request

The app itself reaches the internet only in the cases below. Everything else is done by
programs you install and run through it (agent CLIs, `git`, `ssh`, `kubectl`, MCP servers),
under their own policies.

| What | Where | When |
|---|---|---|
| Agent turns | The agent CLIs talk to their providers: Claude Code to Anthropic, Codex CLI to OpenAI, Antigravity CLI to Google (Gemini API) | When an agent works, under your own account or API key |
| Call mode | The selected Claude or Codex subscription | Start sends project context for the brief. Answers use project context, any confirmed summary, recent speech and relevant earlier passages from both sides. Enabling Auto suggestions allows background requests for that call. «More detail» also sends relevant project material. Audio stays on the Mac. |
| Prepare a chat summary | Only the selected chat’s subscription | On request, the subscription receives a snapshot of the conversation. The call receives only the summary text you confirm. |
| Limits of a subscription | The same CLIs (`/usage`, `codex app-server`) | After turns and every few minutes while the app runs |
| App updates | `github.com` (Releases of this repository) | At most hourly while the macOS app is open. **Can be turned off** in Settings → Application → Privacy |
| CLI versions | `registry.npmjs.org` — the newest Claude Code and Codex | A few times a day; **can be turned off** (same place) |
| Integrations you connect | Google (`accounts.google.com`, `oauth2.googleapis.com`, `gmail.googleapis.com`, `www.googleapis.com`), Slack (`slack.com`), Linear (`api.linear.app`, `mcp.linear.app`), GitHub (`api.github.com`), Rollbar (`api.rollbar.com`), Figma and Atlassian MCP servers, MCP servers you add | Only after you connect them, read-only, when an agent or a page reads them |
| Google sign-in for integrations | Your own OAuth client (client ID and secret you create in Google Cloud) | When you connect a Google account; there is no built-in client |
| App Store Connect and Google Play | `api.appstoreconnect.apple.com`, `oauth2.googleapis.com`, `androidpublisher.googleapis.com`, `playdeveloperreporting.googleapis.com` | Credential checks, app selection and requested reads, including temporary Play edits discarded without publication |
| GitHub through `gh` | `github.com`, `api.github.com` | Link previews, pull requests and their pictures, when you use them |
| Phone notifications | The push service of the phone's browser (Apple's `web.push.apple.com` for an iPhone) | Only for phones you paired through Tailscale |
| Your own servers | PostgreSQL, MySQL, SSH, Kubernetes you add | When you open them |

Nothing is sent before you act: a link (for example «PRIVACY.md» in Settings → Application)
opens in your browser only when you click it.

Calls saves the transcript, project brief and manual answers locally when capture ends.
Imported summaries and automatic answers stay out of call history. Manual answers can
quote a summary. Removing it prevents future use but cannot recall earlier requests.
Paired devices can manage this history. Database backups include it, and the side chat
retention setting applies. Incognito and transcript-only calls are never saved.
«Save to chat» copies one answer into regular chat history. «Continue in side chat» links
the chat to a saved call. For follow-up questions, the original subscription receives the
transcript and brief privately and returns relevant notes to the chat. «Copy call» copies
only a link. Sending it as an attachment lets the original subscription read the full
transcript in pages. Other subscriptions cannot use either link. Deleting the call removes
the links. Chat messages and earlier backups remain subject to their own retention periods.

## API keys and tokens

- Store key files are read when connecting. AgentsSpace saves their contents in the system
  secret store and leaves your original files in place. The server signs requests locally.
  Agents can receive selected store data, including tester contact details and reviews.

- API keys of subscriptions and tokens of integrations are kept **only in the macOS Keychain**,
  never in the database, logs or the app's answers (only the last four characters are shown).
- A subscription's key is given only to the provider's CLI for that subscription's turns (and to
  the commands that CLI runs); its output is masked so the key never reaches logs or the window.
- The CLIs' own sign-ins (Claude Code, Codex CLI) stay in their own folders and the Keychain;
  AgentsSpace starts their sign-in in Terminal and never reads, stores or sends their tokens.
- Gemini works with an API key from Google AI Studio.

## Microphone and speech

Dictation uses Apple's speech recognition on your Mac (`aw-listen`); reading replies aloud uses
the Mac's voices. Both ask for macOS permission first.

## Questions

Open an issue in [the app's repository](https://github.com/NikitaKorchma/agents-space/issues), or for
anything sensitive see [SECURITY.md](SECURITY.md).
