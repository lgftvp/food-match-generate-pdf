## 1. Quantity-Based Label Selection

- [x] 1.1 Update eligible line-item selection to produce one printable entry per originally ordered unit after the existing variant allowlist check passes.
- [x] 1.2 Preserve the current item metadata, order metadata, print date, and empty eligible-result behavior for every printable entry.

## 2. PDF Pagination

- [x] 2.1 Adjust page allocation so a new page is created only when another label remains after a full 14-label page.
- [x] 2.2 Confirm the existing card dimensions, two-column layout, seven-row capacity, and card content remain unchanged.

## 3. Validation

- [x] 3.1 Manually verify exact label counts for an eligible quantity of 6 and for mixed eligible and ineligible line items.
- [x] 3.2 Manually verify PDF page counts for 1, 13, 14, 15, and 28 generated labels, including the absence of trailing blank pages.
- [x] 3.3 Manually verify that no eligible items still return the existing successful one-page blank PDF.
- [x] 3.4 Run the Lambda packaging command with an explicit output directory and confirm the deployment artifact builds successfully.

## 4. Documentation and Delivery Readiness

- [x] 4.1 Update README.md to describe one label per originally ordered eligible unit and the preserved eligibility rules.
- [x] 4.2 Update AGENTS.md to keep agent-facing behavior and implementation guidance synchronized with README.md.
- [x] 4.3 Document the validation evidence and provide the existing deployment and rollback commands without deploying unless separately authorized.

## Validation Evidence

- Eligible quantity 6 produced 6 printable labels; a mixed quantity set produced only the 3 eligible labels.
- Generated page counts were 1 page for 1, 13, and 14 labels; 2 pages for 15 and 28 labels; and 1 blank page for no eligible items.
- `node --check src/services/pdfService.js` completed successfully.
- Strict OpenSpec validation completed successfully.
- A Lambda ZIP was built successfully with `PNPM_CONFIG_IGNORE_SCRIPTS=true pnpm exec node-lambda package --handler index.handler --packageDirectory <output-directory>` and removed after validation.
- The existing `pnpm package` shortcut remains unchanged and currently fails because `node-lambda` 1.3.0 requires `--packageDirectory`; correcting that pre-existing script is outside this change.
- No deployment was performed. The existing deployment command is `pnpm deploy` and requires the configured credentials and explicit deployment authorization. Roll back by restoring the previously approved revision or package and redeploying it through the same workflow.
