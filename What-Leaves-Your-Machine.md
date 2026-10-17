# What leaves your machine

Noted is local-first and means it: notes are files on your disk, there is no account, and there is no telemetry. Three features can reach the network, all of them because you asked them to: the AI assistant, Git and GitHub, and a note made from a web page.

## 1. The AI assistant

Two kinds of provider, and the difference between them is the whole question:

| Provider | Where your text goes |
| --- | --- |
| A cloud service: OpenAI, Anthropic, Google Gemini, OpenRouter, Groq, Mistral AI, DeepSeek, xAI (Grok), Together AI, Fireworks AI, Cerebras, Hugging Face, Perplexity | **To that company's servers** |
| A server on this computer: LM Studio (`localhost:1234`), Ollama (`localhost:11434`), Unsloth Studio, llama.cpp server, vLLM, Jan | Nowhere. It stays on the machine |

The same applies to embeddings, when you turn them on: the sections of your notes are sent to the provider you chose to be turned into vectors.

Choosing a cloud provider means the note content in the request, the selection, the chat context, whatever the feature sends, is transmitted to a third party under their terms. That is not a criticism: it is what using a hosted model is. It is worth being deliberate about it in an app whose selling point is that your notes stay put.

**If you want the local-first property to hold completely, use a model on this computer** (LM Studio, Ollama or another local server). Leave the model blank and Noted auto-detects one.

### PII masking, and what it is not

Before a request goes to a **cloud** provider, an optional filter masks personal data. Text sent to a **local** provider goes verbatim, correctly, since it never leaves the machine.

Toggle it under **Settings → Editor → PII masking**. The chat panel shows a shield and how many items were masked.

The documentation is careful about the limits and so is this page: **it is a best-effort filter over common patterns, not a security boundary.** It catches an email address and a phone number. It does not catch a client name, an unreleased product, a strategy, or a sentence that is sensitive because of what it says rather than what it contains.

The useful mental model: masking reduces accidental disclosure of structured identifiers. It does not make a confidential note safe to send to a third party. For that, the answer is a local provider or no AI on that note.

## 2. Git and GitHub

Status, commit, push and pull requests. Your notes go wherever you push them, with the properties of that remote. A private repository on a hosted service is a copy of your vault on someone else's infrastructure, which may be exactly what you want, and is worth naming.

**Save as Gist** (in the share menu) sends the open note to GitHub as a gist, private or public as you choose, with the GitHub token from **Settings → Integrations**. A private gist is unlisted, not secret: anyone with its address can read it.

## 3. A note from a web page

**File → Note from a web page or text…** fetches the address you give, so that site's server sees the request, as it would from a browser. The fetch refuses this machine, your local network and cloud-metadata addresses, checked at every connection and every redirect, with limits on size and time. The text is then summarised by your AI provider, which brings the first section of this page into play: with **Only with a model on this computer**, a cloud model is refused before anything is fetched or sent.

## And one that does not

Update checks contact GitHub on launch to see whether a newer release exists, and **nothing downloads without your say-so**. That is a version check, not telemetry: nothing about you or your notes goes with it.

## Where credentials live

API keys and tokens are stored with Electron's `safeStorage` **when available**, which on macOS means the system keychain. The qualifier matters: where the platform does not provide it, the protection is weaker. If you use a cloud provider on Linux, treat the key as you would any credential in a config file.

## A configuration that is genuinely local

1. A model on this computer as the AI provider (Ollama, LM Studio or another local server)
2. PII masking on anyway, since it costs nothing
3. Git remote either absent, or a repository you control; no gists
4. Notes from web pages only for pages you would open in a browser anyway
5. Everything else is already local: search, wikilinks, history, export

That gives you the full feature set with no third party in the loop.
