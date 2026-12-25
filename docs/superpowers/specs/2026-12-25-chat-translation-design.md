# Live chat translation: design

Status: draft, waiting for approval. Nothing here has been built or timed yet.

## Intent

Players who speak English, Russian, Spanish and Chinese share one s&box server. Each should be able to
read typed chat in their own language, moments after it is sent, with no per-message fee.

## Goals

- The original message appears at normal chat speed. Translation never delays or blocks it.
- The translation appears on its own line underneath, only for players who need it.
- Everything runs on the owner's US-East bare-metal server. Chat text is not sent to a third party.
- If the translator is slow or down, chat carries on exactly as it does today.

## Non-goals

- Voice chat, party chat, and saving chat history.
- Languages beyond the four above in the first version.
- Replacing the built-in chat box, or swapping text in place.

## What the player sees

```
Ivan: кто идёт на базу?
🌐 Ivan: who's going to the base?
```

A player whose game is already in Russian sees only the first line. Each player can turn translations off.

## Approaches considered

| Approach | Trade-off | Outcome |
|---|---|---|
| Built-in chat, translation underneath | Least work; a busy chat gets longer | Proposed layout |
| Custom chat box, swap in place | Cleanest look; chat UI, mutes and filtering to maintain | Rejected for now |
| Free tier of a paid API | Quickest start; text leaves the server and there is a monthly cap | Rejected: owner chose to self-host |
| Own model on own server | No per-message fee, private; needs CPU or GPU headroom | **Chosen by the owner** |

## Assumption

The s&box **dedicated server runs on the same machine** as the translator. If it does not, the translator
needs a domain, HTTPS and a shared secret, because the engine blocks bare IP and private addresses.

## Parts

```
player -> s&box dedicated server -> translator service -> Ollama (TranslateGemma 4B)
                 |                   localhost:8080       localhost:11434
                 +-> each player: translation in their language
```

### 1. Game component (C#, in the game project)

- **Language:** each client tells the host its `Language.SelectedCode` on joining, and again if it changes.
  The host accepts only known codes and keeps one per connection.
- **Sending:** on the host only, `IChatEvent.OnChatMessage` ignores messages with no sender (notices),
  then starts a background HTTP request to `http://localhost:8080/translate`. It must not wait for it.
- **Receiving:** the host sends each result with a host-only broadcast RPC, filtered with
  `Rpc.FilterInclude` to players using that language. It carries the sender's connection ID and the text.
- **Showing:** the client skips muted senders (`Chat.IsMuted`), applies `Steam.FilterChat`, and calls
  `Chat.AddText`. This raises another chat event with no sender, which the rule above ignores.
- **Limits:** drop a result more than 10 seconds old. After repeated failures, pause requests for 30 seconds.
- **Recipients:** if the game limits who sees a message (team chat, for example), the translation must go
  to the same players. The game's own filter has to be shared with this component.

### 2. Translator service (small ASP.NET Core program)

`POST /translate`, listening on localhost only:

```json
{ "text": "кто идёт на базу?", "targets": ["en", "es", "zh-cn"] }
```

```json
{ "source": "ru", "translations": { "en": "who's going to the base?", "es": "...", "zh-cn": "..." } }
```

- **Skips** links, numbers, emoji-only lines and lines already in the target language.
- **Detects language** by script first (Cyrillic is Russian, Han is Chinese), then uses a small offline
  library to tell Spanish from English. When unsure, it returns nothing rather than a bad guess.
- **Glossary:** a small editable file for game slang and names that should not be translated.
- **Cache:** the last 10,000 results, in memory only.
- **Queue:** short and capped. When it is full, new requests are refused so chat never builds a backlog.
- **Output checks:** one line, length-capped, and dropped if it matches the original.
- **Logging:** counts and timings only, never message text.

### 3. Model

TranslateGemma 4B through Ollama (`translategemma:4b`, a 3.3 GB download). It needs a source and a target
language code for every request, which is why the service detects the language first.

| s&box code | Model code |
|---|---|
| `en`, `en-pt` | `en` |
| `ru` | `ru` |
| `es`, `es-419` | `es` |
| `zh-cn` | `zh-Hans` |
| `zh-tw` | `zh-Hant` |

The model name is a setting, so another one can be tried without touching the game.

## Safety

- Ports 8080 and 11434 stay bound to localhost and closed in the firewall.
- Chat text is untrusted. Model output is only ever shown as text and never run or acted on.
- s&box already limits each player to one message every 0.66 seconds. The queue cap covers the rest.
- The Gemma terms require passing on Google's usage restrictions, so the game's rules page needs a line on it.

## First step: time it before building

Run about 50 real chat lines through the model on the actual server while the game server is running.

- **Pass:** 95% of single translations finish within 2 seconds, and the game server's tick rate holds.
- **Fail:** limit the CPU threads, or try a smaller model or a GPU, before writing any game code.

## Left to the builder

The detection library, the exact cache and queue code, and how the on/off setting is presented.

## Still needed from the owner

- Confirmation that the dedicated server shares the machine.
- Its CPU, memory and GPU details.
- The game project's repository. This one is the s&box engine, so the game code should not live here.
