# 📜 telegram-to-markdown

Convert a Telegram chat into human-readable and LLM-friendly Markdown. Exports messages with their replies and attachments, but keeps the output minimalistic: as if you were reading the chat.

> [!TIP]
> Example output:
> ```markdown
> # Sleepy Cats
> 
> ## 2026-04-18
> 
> ### Luna · 08:12
> 
> mrrp
> 
> ### Mochi · 08:13
> 
> meow meow, breakfast soon?
> 
> ### Nori · 08:15
> - Reply to: "meow meow, breakfast soon?"
> 
> **Absolutely**. The bowl is ~~empty~~ `under review`.
> 
> ### Poppy · 08:20
> - Attached sticker: 😴
> 
> ### Bean · 08:24
> - Forwarded from: Midnight Cats
> - Attached photo
> - Reactions: 😻 3, ❤️ 1
> 
> sleepy loaf formation detected
> 
> ### Theo · 08:31
> - Attached poll: Best nap spot? (Multiple choice)
>  - Sunny window
>  - Fresh laundry
>  - Human keyboard
> ```

<br>

## Set up as dependency

`telegram-to-markdown` is a Telethon package. Install with pip/uv/etc:

```shell
pip install telegram-to-markdown
```

Compatible with [Folds](https://pcraft.dev/folds) bot framework (pass the bot as the client).

## Set up for one-off use

TGPy is recommended for running scripts in Telegram!

1. [Start TGPy](https://tgpy.dev)
2. Install `telegram-to-markdown` to the TGPy environment
3. <details>
   <summary>Run the snippet</summary>
   
   ```python
   from telegram_to_markdown import export
   
   await export(client, msg.chat, 'export.md', limit=100)
   await msg.respond(file='export.md')
   return 'Chat exported!'
   ```
   </details>

## Usage

```python
from telegram_to_markdown import export

await export(client, chat, output_path, limit=1000)
```

- client: Telethon `TelegramClient`
- chat: username/link of any chat or ID/title of a known chat. "me" for saved messages
- output_path: optional output path or writable text stream
- limit: number of recent messages

## License

MIT
