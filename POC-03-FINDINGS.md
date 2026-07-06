# PoC #03 — Gemini Search CLI Experiments

## Τι δοκιμάσαμε
End-to-end Gemini File Search pipeline μέσω gemini-nav CLI:
profile creation → store creation → PDF upload → RAG query με citations.

## Setup
- Tool: gemini-nav CLI (αυτό το repo)
- Documents: 3 English shipping market reports (Drewry, Marsoft, SIW)
- Query language: English + Greek (cross-language test → βλ. PoC #04)

## Commands που τρέξαμε
```bash
gemini-nav profile-add nbg-profile
gemini-nav store-create nbg-store
gemini-nav doc-upload drewry-dry-bulk-2026-05.pdf
gemini-nav doc-upload marsoft-containership-2026-q2.pdf
gemini-nav doc-upload siw-issue-1724-2026-05-22.pdf
gemini-nav query "What are the current bulk carrier freight rate trends?"
```

## Findings

| Metric | Αποτέλεσμα |
|--------|------------|
| RAG quality | ✅ Πλήρης απάντηση με citations |
| Citation accuracy | ✅ Byte-accurate, page refs, excerpts |
| Cross-corpus query | ✅ 7 citations από 4 docs σε 1 query |
| Greek query → EN docs | ✅ Gap κλειστό (multilingual embeddings) |
| EN query cost | ~€0.03 |
| EL query cost | ~€0.05 (+67% λόγω UTF-8 token inflation) |

## Bug Found & Fixed (αυτό το branch)
**Greek filenames crash** το Google SDK — Latin-1 HTTP header limitation.
Ελληνικοί χαρακτήρες στο filename → `UnicodeEncodeError` κατά το upload.

**Fix:** `stageForUpload()` helper — rename σε ASCII-safe filename πριν το upload,
restore original name μετά. Byte offsets για citations: Buffer αντί string.length.

**Branch:** `fix/non-latin1-upload-filenames` (αυτό το branch)
**Status:** ✅ Fixed, pushed στο LiTseri fork — pending PR decision από διευθυντή.
