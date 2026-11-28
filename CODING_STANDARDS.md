# Coding standards (applied in review)

Rules a reviewer checks on every diff. Mechanical rules belong in tests or linters, not here.

## Account actions
Code that triggers a rate-limited action on the Kaggle account (a competition submission, a kernel push) is **idempotent by local record**:
- It writes a local stamp *before* the action, and that stamp alone blocks a repeat. The remote listing can lag or be unreachable, so it never serves as the only guard.
- It treats any remote state it does not recognise as "wait", never as "settled".
- Every unattended path into the action has a test showing a second run does nothing.

Origin: the 2026-11-25 review of `scripts/daily_draws.sh` found both gaps (see `src/g4agent/draws.py`).
