# ppq ai claude: can you run Claude without a subscription? PayPerQ setup for Claude Code and Claude Desktop, model prices, and what stays private

Yes, you can. PayPerQ (PPQ) is a pay-per-prompt gateway that connects to Anthropic, OpenAI, Google and other model providers, and both Claude Code and Claude Desktop work through it with an API key instead of a card-linked subscription. There is nothing monthly to pay: you top up a prepaid balance from as little as **$0.10**, every message is billed per token at that model's own rate, and PPQ puts the average chat user at about **$4 a month**, roughly 1 cent per query.

This guide covers the two official connection paths (Claude Code and Claude Desktop), what Claude models actually cost on PPQ, where the pay-per-use math breaks even against a subscription, and the privacy limits PPQ itself admits to, which most tutorials leave out.

> **Quick pick:** PayPerQ has no plans to compare, because there are no subscription tiers at all. You fund a balance, pick a model, and pay per message. A Free Model option costs nothing at all, so you can test the whole setup before spending anything. If that fits how you use Claude, 👉 [top up from $0.10 and get a PayPerQ API key](https://ppq.ai/invite/febae3ed)

## How PayPerQ billing works

PayPerQ charges per message, not per month. Every model in the catalog has its own token price, and your balance is deducted as you use it. You can start with a top-up of $0.10 and the official figure for a typical chat user is about $4 a month.

One thing to understand before you put real money in: PPQ needs no email, name or phone number. It issues you a **credit ID**, and that ID behaves like cash. Whoever holds it can spend the balance, and PPQ cannot recover it for you if you lose it. Store it somewhere safe, or add a passkey or an email, Google or GitHub login as a way back in.

| Option | Price | How you're billed | What it covers |
| --- | --- | --- | --- |
| Free Model | $0 | Nothing, pick it in the model menu | Fully free chat on PPQ's free model |
| Pay-per-use balance | Top up from **$0.10** | Per message, by tokens, at each model's own rate | Every model in the catalog, including Claude |

Payment runs through Bitcoin, Lightning, Monero, stablecoins or a card. A card does get tied to your credit ID inside PPQ, though never at the model provider itself. If that association matters to you, pay with crypto instead.

## What Claude models cost on PPQ

PPQ's model catalog at `api.ppq.ai/v1/models` lists every model with its current per-token pricing. Claude Code and Claude Desktop both read model IDs from this catalog, and you can drop the provider prefix, so `anthropic/claude-haiku-5.5` and `claude-haiku-5.5` refer to the same model.

| Model ID | Input per 1M tokens | Output per 1M tokens |
| --- | --- | --- |
| `anthropic/claude-haiku-5.5` | **$0.1055** | **$0.5275** |
| `claude-sonnet-5.5` | Current price in the live catalog | Current price in the live catalog |
| `claude-opus-5.5` | Current price in the live catalog | Current price in the live catalog |

The Haiku figures come from PPQ's own Claude Desktop guide (updated October 28, 2026). Prices shift often enough that you should treat the catalog as the only source of truth for Sonnet and Opus, rather than any blog listing, including this one. There is also an `auto` option: send it and PPQ picks a model per request, billing you at the rate of whichever model actually answers.

Every model in the menu is tagged with a privacy tier, **Anon, ZDR or TEE**, which matters for the section at the end of this article.

## Setting up Claude Code with PayPerQ

Claude Code normally runs on a paid subscription. With a PPQ key you pay per use, and you are not limited to Anthropic models either; Claude Code can be pointed at any of the hundreds of models PPQ serves.

1. Copy your API key from `ppq.ai/api-docs` (it starts with `sk-`), or create a dedicated one at `ppq.ai/api-keys`.
2. Edit `~/.claude/settings.json` and add an `env` block:

json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.ppq.ai",
    "ANTHROPIC_AUTH_TOKEN": "<your PayPerQ API key>",
    "ANTHROPIC_API_KEY": ""
  }
}


3. Start Claude Code and run `/status`. You should see `Anthropic base URL: https://api.ppq.ai`. If that line is missing, the JSON is invalid or the file is in the wrong place.
4. Send a short prompt, then confirm the request appears in your usage history at `ppq.ai/account-activity`.

For the VS Code extension, put the same variables in `claudeCode.environmentVariables` instead; the extension checks credentials from that setting before launching, and values in `settings.json` reach the spawned process but not the extension's own login check. Turn on `claudeCode.disableLoginPrompt` if it still asks you to sign in.

Two details worth knowing, because they cause most of the 401 errors people hit:

- **The settings file beats your shell.** If `ANTHROPIC_AUTH_TOKEN` is set in `settings.json`, that value wins even when you export a different one in your terminal. Run `/status` to see which source is actually active.
- **An old login lingers.** A previously saved Anthropic account login stays on the machine. Run `/logout` inside Claude Code to clear it so the PPQ credential is the one in use. A revoked or mistyped key shows `401 API key not found or has been revoked`, retried about ten times over four minutes.

If you want Claude Code's internal `opus`, `sonnet` and `haiku` names to resolve to other models, add `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL` and `ANTHROPIC_DEFAULT_HAIKU_MODEL` to the same `env` block, using exact IDs from the catalog. Any substitute model must list `tools` in its `supported_parameters`, or agentic tool calls will fail.

One honest caveat from Anthropic's own documentation: Anthropic doesn't endorse, maintain or audit third-party gateways, and doesn't support routing Claude Code to non-Claude models through one. Claude models through PPQ behave normally; non-Claude substitutes are outside what Anthropic supports.

👉 [Create your PayPerQ API key and skip the subscription](https://ppq.ai/invite/febae3ed)

## Running Claude Code fully private through the local proxy

Standard requests through PPQ already hide your identity from the model provider, but on most models the provider itself can still read your prompt. For coding sessions where you want neither PPQ nor the provider to see the content, PPQ offers TEE models that run inside hardware enclaves, and a local proxy that verifies them before sending anything.

Install Node.js 20 or later, then run:

bash
PPQ_API_KEY=<your key> npx ppq-private-mode


The proxy verifies the enclave's attestation against the published code fingerprint and prints `Attestation verified` before listening on `http://127.0.0.1:8787`. Point Claude Code at it by changing the `env` block: `ANTHROPIC_BASE_URL` becomes `http://127.0.0.1:8787`, with a model like `private/glm-5-3` as your main model and `private/deepseek-v4-1-flash` as the small fast one. To go back to the regular route, restore `https://api.ppq.ai` and remove the model lines.

## Setting up Claude Desktop with PayPerQ

Claude Desktop is Anthropic's native app for Mac and Windows, with a Linux beta for Ubuntu 22.04+ and Debian 12+. Anthropic documents a third-party inference mode that routes the app's requests to a gateway you configure, and PPQ's guide walks through it in detail. The short version:

1. Install Claude Desktop from Anthropic's download page, but **do not sign in**.
2. Under **Help > Troubleshooting**, click **Enable Developer Mode…** and confirm. A **Developer** menu appears in the menu bar.
3. Choose **Configure Third-Party Inference…** from that menu. Under Gateway credentials, set Credential kind to `Static API key`, Gateway base URL to `https://api.ppq.ai`, Gateway API key to your PPQ key, and Gateway auth scheme to `bearer`.
4. Click **Test connection**. You want two lines: model discovery showing a count of found models, and a 1-token completion through your static key.
5. Click **Apply Changes**, then **Save & Restart**. If a sign-in screen appears, choose the option to start in third-party mode. The main screen should read **You're using Gateway**.
6. Pick a Claude model from the picker (it reads PPQ's catalog directly), send a test message, and confirm the spend shows up at `ppq.ai/account-activity`.

Common snags: the Developer menu can vanish after the restart into third-party mode, in which case re-enable it once and it stays on; a 401 usually means a wrong credential kind, base URL or auth scheme, extra whitespace in the key, or a revoked key; "insufficient credits" means exactly what it says, top up and retry. If a model you expect doesn't appear in the picker, fetch `https://api.ppq.ai/v1/models` directly to confirm it's live, since auto-discovery only surfaces models with recognizably Claude IDs. Other models can be added manually through the Model list setting, where each entry's `name` must exactly match the catalog's `id`.

👉 [Set up your PayPerQ key for Claude Desktop](https://ppq.ai/invite/febae3ed)

## What it actually costs, and when a subscription is cheaper

PPQ's own numbers: the average chat user spends about $4 a month, against $20+ for a single premium chatbot subscription. At that ~1 cent per query average, a subscription-sized budget of $20 buys roughly 2,000 queries a month.

Coding agents change the math, though. Claude Code burns far more tokens per task than a chat session, sometimes per single file edit, so the chat average doesn't transfer. The practical way to decide: use PPQ for a week of your real workload, check `ppq.ai/account-activity` for your per-request spend, and compare your monthly run rate against what a subscription would cost. Under roughly $20 a month of actual usage, pay-per-use wins and you keep the flexibility of switching models per task. A full-time daily agent workload that consistently clears $20–25 a month is the point where a flat subscription starts making sense.

Also note PPQ imposes no account-level rate limits, but the underlying models can still return HTTP 429 at their own limits.

## What PayPerQ can and can't see

This is the part most setup guides skip, and PPQ's FAQ is unusually candid about it. Text chats from the web app and the API are processed inside an AWS Nitro Enclave, a machine that neither PPQ staff nor AWS can log into. The TLS connection from your device terminates inside that enclave, so your prompt and the reply are only decrypted there. PPQ's servers see billing metadata: your credit ID, the model, token counts and timestamps. The enclave code is open source, and the web app checks its AWS-signed attestation against the published build before sending anything.

Three limits PPQ states plainly:

- **On most models, the AI provider reads your prompt**, because that's where the model runs. It receives the prompt with no identity attached, but it does receive it. TEE models are the exception: they run on confidential-computing GPUs, so the provider can't read them either.
- **Images, video and audio don't go through the enclave yet.** Only text is covered.
- **Your IP address is visible at the network edge** and is stored with your request records, as with any website.

Where your history lives depends on how you log in: with no account, chats exist only in your browser; with a passkey, they're synced as AES-256-GCM ciphertext PPQ can't read; with an email, Google or GitHub login, an unencrypted copy sits on PPQ's servers; through the API, PPQ keeps no conversation content at all.

## Who should pay per prompt

The rule is straightforward. If you use Claude a few times a week, or want to mix Claude with cheaper models depending on the task, pay-per-use on PPQ will almost certainly cost less than any subscription, and there's no commitment to walk back. If you run Claude Code on agent tasks all day, every day, do the one-week measurement described above before committing either way, because heavy token use is the one pattern where flat subscriptions can come out ahead. And if what you're coding on is sensitive, use the TEE route rather than assuming all models are provider-private, because on most of them they aren't.

Before your first top-up, two checks: save your credit ID somewhere you won't lose it, since PPQ can't restore a lost balance, and glance at the live catalog so you know what your chosen Claude model currently costs.

👉 [Start with $0.10 on PayPerQ and pick your model](https://ppq.ai/invite/febae3ed)
