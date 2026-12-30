# QA Wallet Transfer Assessment

QA assessment artefacts for a Naira wallet-to-bank transfer feature.

## Repository contents

| Section | Artefact | Status |
|---|---|---|
| 01 – Test analysis | [Transfer feature QA interview assessment](01-test-analysis/Transfer_Feature_QA_Interview_Assessment.docx) | Included |
| 02 – API testing | [Functional transfer-flow Postman collection](02-postman/ParaBank_API_Testing_Functional_Transfer_Flow.postman_collection.json) | Included |
| 02 – API testing | [Negative transfer Postman collection](02-postman/ParaBank_API_Testing_Negative_Transfer_Scenarios.postman_collection.json) | Included |
| 03 – Detailed test cases | [Eight detailed test cases](03-detailed-test-cases/Transfer_Feature_8_Detailed_Test_Cases.xlsx) | Included |
| 04 – Evidence | Postman run and time-tracker screenshots | To be added |

## Feature rules covered

- Transfer amount: ₦100 minimum and ₦1,000,000 maximum per transfer.
- Daily transfer limits: Tier 1 ₦50,000; Tier 2 ₦200,000; Tier 3 ₦5,000,000.
- Transfer fee: ₦25 for amounts up to and including ₦5,000; ₦50 above ₦5,000.
- Wallet balance must cover the transfer amount plus fee.
- Beneficiary confirmation and a valid four-digit transaction PIN are required.
- Three incorrect PIN attempts trigger a 24-hour transfer lock.
- Bank timeouts should produce a Pending state, with a later failure resulting in a reversal.
- A customer must not transfer to their own account.
- Retrying a transfer must not create duplicate debits.

## Running the Postman collections

The collections target the ParaBank demo API and are intended to be run in this order:

1. Import the functional transfer-flow collection.
2. Configure a local Postman environment with the required `baseUrl`, `username`, `password`, `fromAccountId`, and `toAccountId` variables.
3. Run the functional flow to establish the test accounts and baseline state.
4. Import and run the negative transfer scenarios using the same environment.
5. Review each request's test results and response details.

The environment export is intentionally not included in this initial repository snapshot. Add a sanitised environment export after checking it for credentials, access tokens, account data, and other sensitive values. Do not commit real passwords, tokens, or personal financial information to this public repository.

## Execution evidence and results

The negative Postman run was reported as 18 tests executed: 15 passed and 3 failed, with zero execution errors. The failures should be investigated and documented; they are retained as test findings rather than represented as successful checks. The Postman runner screenshot is pending upload.

The time-tracker screenshot was reported as showing approximately 3 hours of recorded work (3 hours and 56 seconds). The original screenshot is pending upload, so this duration is a provisional transcription and should be checked against the evidence image when added.

## Assumptions and limitations

- ParaBank is a demo banking API, not a production Nigerian wallet or interbank transfer service.
- The demo API does not necessarily implement every business rule in the wallet-transfer assessment. Where the demo system cannot model a requirement (for example, KYC tiers, fees, PIN lockout, idempotency or delayed bank callbacks), the requirement is documented as a test design expectation rather than claimed as verified behaviour.
- Test results reflect the execution evidence available at the time of assessment.
- The assessment analysis and detailed test cases are design artefacts; they do not imply that every scenario was executed.

## Remaining items to add

- Sanitised Postman environment JSON.
- Postman negative-run screenshot.
- Time-tracker screenshot.
- Any additional section documents or evidence required by the assessment brief.

## Suggested local run

Use Postman Desktop or Postman Web with the Desktop Agent. Import the two collection JSON files and configure the environment variables listed above. Run the functional flow before the negative scenarios.

---
