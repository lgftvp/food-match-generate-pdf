## Why

Foodmatch currently generates one label per eligible Shopify order line item even when the customer ordered multiple units. This under-produces labels for fulfillment and needs to be corrected so the PDF reflects the originally ordered quantity.

## What Changes

- Generate one label for each originally ordered unit of every variant-eligible line item.
- Preserve the existing `ALLOWED_VARIANT_NAMES` eligibility filter before applying quantity-based expansion.
- Preserve the existing successful blank PDF when no line items are eligible.
- Prevent an extra blank page when the generated label count exactly fills a PDF page.
- Supersede the previous quantity-independent label-count rule from `filter-labels-by-variant-size`.

## Capabilities

### New Capabilities

- `ordered-quantity-label-generation`: Defines label cardinality from Shopify ordered quantity while preserving variant eligibility and correct PDF pagination.

### Modified Capabilities

None. No capability has been promoted to `openspec/specs/`; this change introduces the revised behavior as a new capability and explicitly supersedes the completed change's quantity-independent rule.

## Impact

- PDF item selection and page-layout logic in `src/services/pdfService.js`.
- Existing normalized `LineItem.quantity` data from `src/services/shopifyService.js`; no Shopify query, API version, OAuth scope, event contract, or dependency changes are required.
- Human and agent documentation that currently describes one label per eligible line item.
- PDF size and Lambda execution resources will scale with the total eligible ordered quantity.
