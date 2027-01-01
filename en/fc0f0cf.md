# QuixPOS Changelog — `fc0f0cf`

- **Commit:** `fc0f0cfd0d231f24d3ef415d1844341910daa0fd` (`fc0f0cf`)
- **Date:** 2027-01-01

## Short Summary

Updated embedded QuixPOS server & Mgmt with FinTS 3.0 sync/TAN transactions, Order Accounts management, webshop order extensions, built-in QuixPOS KB AI skill, and GPT-6-Luna default LLM

## Summary

Updated the embedded QuixPOS server (`quixposserver-v0.1.0.aar`, `dashrust 8e003c5` / `c0958b9` + `dashfront b600a40`) and embedded `/POS/*` web bundle (`fc0f0cf`):

- **FinTS 3.0 banking sync (schema v45):** Added full FinTS 3.0 synchronization with upstream bank account discovery, TAN challenge flow, and a synced transactions UI in QuixPOS Mgmt.
- **Payments & order accounts:** Added the **Auftrag Konten** management page under **Zahlungen** with account editing, merging, and payment statistics, plus a warning and double confirmation before recursively deleting parent articles with variation children.
- **Webshop order sync (`POST /v1/order`):** Added extended order metadata, shippable flags, address upsert, and PDF/XML attachment support.
- **AI assistant, Knowledge Base & images:** Replaced the `tencent/hy4.1-flash` default LLM preset with `openai/gpt-6-luna`, bundled the virtual QuixPOS Knowledge Base skill (`skills/quixpos-kb/`, 405 screenshots) with improved subagent planning and tool cost notes, added automatic transparent/monocolored wing cropping on downloaded images, fixed dark thumbnail bars in chat Markdown image previews, and stripped inline webchat Markdown images from Telegram replies.
