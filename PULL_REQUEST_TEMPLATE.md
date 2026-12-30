## Summary
Briefly describe what this PR adds, fixes, or verifies.

## Type of Change
- [ ] Network verification receipt (`T1`–`T6`)
- [ ] Code / CLI / methodology improvement
- [ ] Documentation or metadata update

## Verification Checklist
- [ ] Local tests / receipt checks pass (`pytest -q` and/or `conjecture-lab net verify --all`)
- [ ] **If submitting `T1_lit_audit`**: exact `strict_query` & `broad_query` recorded in `parameters`, representative OpenAlex Work IDs/DOIs listed in `notes`, and manual relevance screening performed before finalizing the verdict
- [ ] **If submitting `T3_dnds_phylo` or compute receipts**: real external sequence/compute evidence attached with verified `artifact_sha256` under `network/artifacts/`
- [ ] Optional: If you are eligible for `CITATION.cff` / `CONTRIBUTORS.md`, let us know your preferred display name, affiliation, or ORCID in the PR description or comments