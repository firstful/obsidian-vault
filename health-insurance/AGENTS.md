# Health Insurance — Agent Instructions

- This folder holds UnitedHealthcare (UHC) documents downloaded from myuhc.com.
- `explanation-of-benefits/` and `health-statements/` are split by the year in
  the source filename; `tax-forms/` and `enrollment/` hold the remaining types.
- Each PDF has a sibling note with frontmatter (`type: insurance-document`,
  `document_type`, `document_date`, `patients`, `claim_numbers`, `providers`).
- `Health Insurance.base` is the only index/rollup. Don't hand-maintain tables.
- Dates in source filenames are document dates, not calendar events. Dated
  deadlines/appointments still belong in `calendar/`.
- Downloads were deduplicated by normalized extracted text. `UHC Duplicate
  Downloads` records every skipped filename; don't re-add those copies.
- Therapy-related documents are tagged `specialized-therapy` and linked from
  `UHC Specialized Therapy Claim`.
