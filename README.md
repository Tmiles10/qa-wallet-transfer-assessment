# QA Wallet Transfer Assessment

A QA assessment of a Naira mobile-wallet-to-bank transfer feature. This repository is being assembled in stages; files marked **to be added** are not yet committed.

## Feature rules in scope

- Per-transfer amount: ₦100 minimum and ₦1,000,000 maximum.
- Daily sent limits: Tier 1 ₦50,000; Tier 2 ₦200,000; Tier 3 ₦5,000,000.
- Fee: ₦25 for transfers up to and including ₦5,000; ₦50 above ₦5,000.
- Wallet balance must cover principal plus fee.
- Beneficiary confirmation and a four-digit transaction PIN are required.
- Three incorrect PIN attempts trigger a 24-hour transfer lock.
- Bank timeouts should remain Pending until the outcome is known; failed transfers should be reversed.
- Own-account transfers must be blocked.
- Retrying the same transfer must not create duplicate debits.

## Repository structure

```text
qa-wallet-transfer-assessment/
├── README.md
├── 01-test-analysis/          # Word assessment document — to be added
├── 02-postman/
│   ├── collections/           # Postman collection exports — to be added
│   ├── environments/          # Sanitised environment export — to be added
│   └── run-evidence/          # Runner output/evidence — to be added
├── 03-detailed-test-cases/    # Excel test-case workbook — to be added
└── evidence/
    ├── time-tracker/          # Clockify screenshot — to be added
    └── postman-negative-run/  # Negative run screenshot — to be added
```

## Negative Postman run evidence

The captured run summary shows:

| Metric | Result |
|---|---:|
| Total tests | 18 |
| Passed | 15 |
| Failed | 3 |
| Skipped | 0 |
| Errors | 0 |
| Duration | 4.871 seconds |
| Average response time | 603 ms |

The three failed assertions were for zero amount, negative amount, and an amount greater than the source balance. In the captured run, these requests received HTTP 200 and failed the assertion that the invalid transfer should be rejected. This is a test finding to investigate against the API contract; it should not be described as a confirmed defect in the target wallet product without validating the demo API's expected behaviour.

## Time tracking

The Clockify screenshot records **03:00:56** for the captured work period (3 hours, 56 seconds). The screenshot will be placed in `evidence/time-tracker/`.

## Running the Postman checks

1. Import the relevant collection JSON files from `02-postman/collections/`.
2. Import a sanitised environment JSON from `02-postman/environments/`.
3. Populate required variables with demo/test values.
4. Run the functional flow before the negative scenarios when the collection setup requires it.
5. Review the Collection Runner summary and individual request/response assertions.
6. Save run evidence under `02-postman/run-evidence/`.

Never commit real credentials, access tokens, or personal financial information. Use placeholders in any public environment export.

## Test approach and highest risks

The analysis uses boundary-value analysis, equivalence partitioning, negative testing, state-transition testing, concurrency testing, and API-level verification.

Highest-risk areas:
1. Duplicate debit or idempotency failure.
2. Incorrect Pending-to-Success/Failed transitions and reversal handling.
3. Race conditions affecting wallet balance and KYC daily limits.

## Assumptions and limitations

- ParaBank is a demo banking API, not a production Nigerian wallet or interbank transfer service.
- The demo API may not implement all business rules in the target feature. Where it cannot model a rule, record it as a design expectation rather than claiming it was executed.
- Daily-limit consumption/reset rules, fee-refund policy, and treatment of pending transfers require product-owner clarification where not explicit.
- A passing API assertion alone does not prove correct ledger settlement; reconcile the transfer record, wallet ledger, fee, and reversal where those records are accessible.
- The analysis document and test-case workbook are deliverables to be added; this README does not claim every designed scenario has been executed.

## Remaining work

- Add the Word assessment document.
- Add both Postman collection JSON exports and a sanitised environment export.
- Add the Excel detailed test-case workbook.
- Add the Clockify and Postman negative-run screenshots.
- Add any remaining section-specific documents/evidence required by the assessment brief.

## Public-repository security

This repository is public. Use fictional/demo data only. Remove or replace secrets, bearer tokens, passwords, personal identifiers, and real bank details before committing files.
