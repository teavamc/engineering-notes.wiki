[All reports](https://github.com/teavamc/engineering-notes/wiki) · [Multica](https://github.com/teavamc/engineering-notes/wiki/multica)

# An error message extended the cleanup retry to fifteen minutes

[PR #13031](https://github.com/multica-ai/multica/pull/13031) · Multica · 2026-12-17 · By [teavamc](https://github.com/teavamc/engineering-notes)

I saw an account cleanup keep its original lease when it should have retried after two minutes.

## Before the fix

![27 cleanup failures at the retry boundary. Before the change, 15 old leases kept.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/multica-13031-before-760x184.svg)

*Figure 1. 27 cleanup failures at the retry boundary — 15 old leases kept.*

## How I reproduced it

I claimed disposable cleanup rows on PostgreSQL 17.12 and tested nine error inputs three times each. I read the resulting interval from the database.

## Root cause

Cutting a multibyte character at byte 2,000 invalidated the retry update. PostgreSQL also discarded its progress report and kept the 900-second lease.

## After the fix

I sanitized the text and cut it at a UTF-8 boundary. The byte budget, lease duration and backoff formula stayed the same.

![27 cleanup failures at the retry boundary. After the change, 0 old leases kept.](https://raw.githubusercontent.com/teavamc/engineering-notes/main/docs/figures/multica-13031-after-760x184.svg)

*Figure 2. 27 cleanup failures at the retry boundary — 0 old leases kept.*

## Verification and limits

Fifteen of the original 27 trials kept the old lease. All 27 patched trials recorded the error, progress and expected 120-second first retry.

[Review the patch](https://github.com/multica-ai/multica/pull/13031/files) · [PR revision 235204c](https://github.com/multica-ai/multica/pull/13031/commits/235204c5ecceecc407fd4af990fb4676b56d5ce2)
