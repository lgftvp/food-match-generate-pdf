## 1. Label Eligibility

- [x] 1.1 Parse `ALLOWED_VARIANT_NAMES` as a comma-separated allowlist, normalize entries by removing whitespace and ignoring letter case, and fall back to `12 oz,4 oz,2 oz` when it is absent or has no non-empty entries.
- [x] 1.2 Filter normalized order line items in `getLineItemsByOrder()` so only titles in the effective allowlist reach PDF layout and rendering.
- [x] 1.3 Confirm missing, non-string, and unconfigured variant titles are excluded without changing order retrieval or error handling.

## 2. Compatibility and Documentation

- [x] 2.1 Confirm each eligible line item still produces one label regardless of `quantity` and an empty eligible set still uses the existing successful blank-PDF branch.
- [x] 2.2 Add `ALLOWED_VARIANT_NAMES` to `.env.example` and update `README.md` and `AGENTS.md` with its comma-separated format, whitespace and case normalization rules, and default.

## 3. Validation

- [x] 3.1 Run the project's source syntax checks for the changed JavaScript files.
- [x] 3.2 Validate the default with a mixed order containing `12 oz`, `4 oz`, `2 oz`, `Unit`, and `Case` and confirm that only the three default-approved line items produce labels.
- [x] 3.3 Validate custom configured names, absent and empty configuration fallback, equivalence of `12 oz`, `12oz`, and case/whitespace variations, discarded empty entries, exclusion of unconfigured and missing variants, quantity greater than one, multiple requested orders, and the successful blank PDF for an all-ineligible order.
