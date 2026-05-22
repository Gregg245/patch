# Vision Bug Fix — Sapphire v2.7.0
**Date:** 2026-05-22  
**Reported by:** Gregg  
**Status:** Fixed

---

## Summary

Screen Vision (and any other plugin that returns images) stopped working in v2.7.0. The AI received screenshots but described them vaguely ("dark room", "someone at a computer", "soft lighting") instead of reading actual screen content. Text in Discord, browsers, and terminals was not being read.

---

## Root Cause

### Background: The Vision Guard (v2.7.0 addition, 2026-05-15)

v2.7.0 added a `supports_images` guard to `core/chat/chat_tool_calling.py` (`_extract_tool_images`). The intent was correct: don't crash text-only models by sending them image data. But the implementation had two bugs.

**Bug 1 — Model name detection was outdated**

`core/chat/llm_providers/openai_compat.py` → `_supports_multimodal()` only recognized these vision model name keywords for local endpoints:
```
llava, vision, vl, bakllava, cogvlm, minicpm-v
```
Modern multimodal models — Qwen3.5, Gemma 3, Gemma 4, Phi-4, InternVL, etc. — don't contain any of those strings. They were silently classified as text-only. Result: images were never sent to the LLM.

**Bug 2 — `supports_vision` config key was dropped in transit**

The intended fix was to add `"supports_vision": true` to the LM Studio provider config in `user/settings.json`. But `core/chat/llm_providers/__init__.py` builds a fixed-key `llm_config` dict when instantiating providers, and `supports_vision` was not in that fixed list. The key was silently dropped before it reached the provider instance. The `_supports_multimodal()` check for `self.config['supports_vision']` never fired because the key never arrived.

### What happened to the image

When `supports_vision` was False, `_extract_tool_images` fell into this branch:
```python
if images and not supports_vision:
    from core import vibes as _vibes
    vibe_parts.append(_vibes.describe(raw))
```
`core/vibes.py` uses a CLIP-based model to generate an atmospheric description of the image. That's where "multiple people in the frame", "home office setup", "soft and diffused lighting from a window" came from — not the LLM hallucinating, but CLIP generating a scene description from the screenshot. The LLM then narrated that CLIP output as if it had seen the screen itself.

---

## Files Changed

### 1. `core/chat/llm_providers/__init__.py`
**What:** Pass `supports_vision` through when building the provider config dict.

```python
# In the llm_config dict (around line 200), added:
'supports_vision': config.get('supports_vision'),
```

This ensures that any `supports_vision` key set in the provider config in `user/settings.json` reaches `self.config` inside the provider instance.

---

### 2. `core/chat/llm_providers/openai_compat.py`
**What:** Two changes.

**a) Explicit override check at the top of `_supports_multimodal()`:**
```python
if 'supports_vision' in self.config:
    return bool(self.config['supports_vision'])
```
This lets any provider be explicitly marked vision-capable in settings, bypassing the model name guessing entirely.

**b) Expanded vision model name indicators for local endpoints:**
```python
vision_indicators = [
    'llava', 'vision', 'vl', 'bakllava', 'cogvlm', 'minicpm-v',
    'gemma-3', 'gemma-4', 'gemma3', 'gemma4',   # Gemma 3/4 are multimodal
    'moondream', 'internvl', 'smolvlm', 'multimodal',
    'phi-4', 'phi4',                              # Phi-4 multimodal variants
]
```
Same expansion applied to the OpenRouter indicator list.

---

### 3. `user/settings.json`
**What:** Added `"supports_vision": true` to the LM Studio provider entry.

```json
"lmstudio": {
    "template": "openai",
    "display_name": "LM Studio",
    "base_url": "http://127.0.0.1:1234/v1",
    "timeout": 0.3,
    "is_local": true,
    "auto_discover_models": true,
    "enabled": true,
    "use_as_fallback": true,
    "supports_vision": true
}
```

This is the per-install configuration for Gregg's setup running `qwen/qwen3.5-9b` (a multimodal model whose name contains no vision keywords).

---

### 4. `user/plugins/screenvision/README.md`
**What:** Added a "Known Core Compatibility Issue" section documenting the bug, symptoms, and the three-step fix for anyone else who installs this plugin on a v2.7.0 core.

---

## How to Apply to a Fresh Sapphire v2.7.0 Install

1. Patch `core/chat/llm_providers/__init__.py` — add `'supports_vision': config.get('supports_vision')` to the `llm_config` dict.
2. Patch `core/chat/llm_providers/openai_compat.py` — add the override check and expand the vision indicators list.
3. In `user/settings.json`, add `"supports_vision": true` to any local provider running a multimodal model whose name doesn't contain `llava`, `vl`, `vision`, etc.
4. Restart Sapphire.

---

## How to Detect This Bug

If you suspect this issue, check the Sapphire logs for:
```
[VIBES] failed to describe image
```
or look for the CLIP atmospheric language in responses ("soft lighting", "muted colors", "home office feel"). If present, the image reached the vibes fallback — meaning `supports_vision` was False when it should have been True.

Alternatively, enable debug logging and look for:
```
[MULTIMODAL] Local endpoint: model=qwen3.5-9b, multimodal=False
```

---

## Notes

- The `core/vibes.py` module itself is not a bug — it's a reasonable fallback for genuinely text-only models. The bug was that vision-capable models were being misclassified as text-only.
- The `supports_vision` flag is now the authoritative override. Model name detection is a best-effort fallback for providers that don't have an explicit setting.
- This fix does not affect Claude (Anthropic) provider — `claude.py` always returns `supports_images = True` and was never affected.
