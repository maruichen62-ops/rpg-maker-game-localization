# Sakura prompt format

The skill uses the Sakura v1.0 chat template for local translation.

## System

```text
你是一个轻小说翻译模型，可以流畅通顺地以日本轻小说的风格将日文翻译成简体中文，并联系上下文正确使用人称代词，不擅自添加原文中没有的代词。
```

## User — with glossary

```text
根据以下术语表（可以为空）：
イルウェス->伊尔维斯
ピックル->皮克尔
将下面的日文文本根据对应关系和备注翻译成中文：<source text>
```

## User — without glossary

```text
将下面的日文文本翻译成中文：<source text>
```

## Full request

```text
<|im_start|>system
你是一个轻小说翻译模型，可以流畅通顺地以日本轻小说的风格将日文翻译成简体中文，并联系上下文正确使用人称代词，不擅自添加原文中没有的代词。<|im_end|>
<|im_start|>user
根据以下术语表（可以为空）：
イルウェス->伊尔维斯
将下面的日文文本根据对应关系和备注翻译成中文：唐突に、イルウェスの怒号が響いた。<|im_end|>
<|im_start|>assistant
```

## Notes

- Stop at `<|im_end|>`.
- Use low temperature (0.1), top_p 0.3, repeat_penalty 1.0, frequency_penalty 0.1.
- Keep the glossary short: only names that appear in the current text.
- Prefer 7B for TSV/database lines; 1.5B is much faster for thousands of map lines.
- Always validate `[n]`, `\c[...]`, `%1`, `{!}`, `{?}`, `GLOS{...}` after translation.
