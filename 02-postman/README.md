# Postman API tests

Place the Postman collection exports in `collections/` and a sanitised environment export in `environments/`.

Suggested files:
- `collections/ParaBank_API_Testing_Functional_Transfer_Flow.postman_collection.json`
- `collections/ParaBank_API_Testing_Negative_Transfer_Scenarios.postman_collection.json`
- `environments/ParaBank_Test_Environment.postman_environment.json`

Run the functional flow first, then the negative scenarios using the same demo environment. Replace all secrets and personal data with safe placeholders before committing. Do not commit real passwords, bearer tokens, API keys, or private account details.

Save Collection Runner screenshots or exported run results in `run-evidence/`.
