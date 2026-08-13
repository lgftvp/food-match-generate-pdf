## Why

The PDF generator currently creates a label for every Shopify order line item, including `Unit` and `Case` variants that do not require labels. Label generation must be limited to the sample-size variants approved by the customer.

## What Changes

- Read valid selected variant titles from the comma-separated `ALLOWED_VARIANT_NAMES` environment variable.
- Default to `12 oz,4 oz,2 oz` when the variable is missing or contains no non-empty names.
- Normalize configured names and selected variant titles by removing whitespace and ignoring letter case.
- Exclude titles outside the effective allowlist and line items without an available variant title.
- Preserve the existing behavior of generating one label per eligible line item regardless of its ordered quantity.
- Preserve the existing successful blank PDF response when no eligible line items remain.

## Capabilities

### New Capabilities

- `variant-label-eligibility`: Defines which Shopify order line items are eligible for PDF label generation based on the selected variant title.

### Modified Capabilities

None. The project does not currently contain baseline OpenSpec capabilities.

## Impact

- PDF item selection in `src/services/pdfService.js` will build the effective allowlist and filter normalized order line items before card layout and rendering.
- `.env.example`, `README.md`, and `AGENTS.md` will document `ALLOWED_VARIANT_NAMES` and its default.
- The existing Shopify Admin GraphQL query and normalized `variantName` field already provide the required selected variant title; no API query, scope, event contract, dependency, or persistence change is required.
- Orders containing only ineligible variants will continue returning a successful blank PDF.
