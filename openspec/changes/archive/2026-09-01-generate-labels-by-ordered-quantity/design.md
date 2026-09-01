## Context

The Shopify Admin GraphQL query already retrieves the non-null integer `LineItem.quantity`, and order normalization retains it on each internal line item. PDF selection currently filters by normalized variant title and appends each eligible line item once. Rendering then draws one card per selected item using a 2-column by 7-row page layout.

The renderer also allocates a new page immediately after filling the fourteenth slot, even when there is no next label. Quantity-based expansion would make this existing trailing-page defect more frequent. See `proposal.md` for the business motivation and `specs/ordered-quantity-label-generation/spec.md` for the behavioral contract.

## Goals / Non-Goals

**Goals:**

- Reuse the ordered quantity already available in the normalized line-item shape.
- Preserve variant eligibility as the gate for all generated labels.
- Keep card drawing independent from label-count policy.
- Allocate a new PDF page only when another label remains to be drawn.

**Non-Goals:**

- Changing the Shopify query, OAuth scopes, API version, or Lambda event contract.
- Using current, refundable, or unfulfilled quantity instead of originally ordered quantity.
- Changing the allowlist syntax, matching rules, card appearance, or 14-label page capacity.
- Adding a quantity cap, persistence, print-history tracking, or duplicate-print prevention.
- Adding line-item pagination beyond the existing first 100 Shopify line items.

## Decisions

### Expand eligible items before layout

After a line item passes the existing variant allowlist, create one printable item entry per ordered unit. Keep the existing rendering loop responsible for one card per printable entry.

This keeps eligibility and label cardinality together while leaving card drawing and layout unaware of Shopify business rules. The alternative of nesting a quantity loop inside PDF rendering would couple page layout to order semantics and make item-count validation less direct.

### Use Shopify ordered quantity without a new configuration layer

Use the normalized `quantity` value already returned by the current Shopify query. Do not add an environment variable, application-level cap, or alternate quantity source.

The client requirement is exact one-per-ordered-unit behavior. A cap would silently under-produce labels, while current or unfulfilled quantities would represent a different business rule.

### Allocate pages only before a pending label requires one

Use an explicit completed-row count for the existing seven-row layout and remove post-draw page allocation after a page reaches 14 labels. When seven rows are complete, the next iteration, if present, creates the next page before drawing.

An explicit row count avoids floating-point boundary errors in the card-height calculation, which can otherwise move the seventh row to a new page and reduce effective capacity to 12 labels. It also prevents a trailing blank page at exact multiples of page capacity without replacing the layout engine.

### Preserve the existing empty-result contract

Keep the explicit one-page blank PDF when no items pass eligibility. This behavior remains externally observable and is separate from the trailing-page defect for non-empty results.

## Risks / Trade-offs

- **Large ordered quantities increase PDF size, memory use, and execution time** → Keep the direct implementation and verify representative multi-page quantities; operational limits remain visible rather than silently truncating labels.
- **The existing Shopify query returns only the first 100 line items** → Document this as unchanged and out of scope; quantity expansion remains correct for every retrieved eligible line item.
- **The new rule supersedes a completed change that explicitly required one label per line item** → Update the current README and AGENTS guidance during implementation so active documentation reflects the newer approved behavior.

## Migration Plan

1. Update PDF selection and pagination logic without changing external contracts.
2. Validate label and page counts for eligible quantity 6; mixed eligibility; counts 1, 13, 14, 15, and 28; and no eligible items.
3. Update README and AGENTS documentation to replace the quantity-independent rule.
4. Package and deploy the Lambda through the existing workflow.
5. Roll back by redeploying the previous Lambda package if label counts or resource use regress.

No data migration, Shopify permission update, or environment-variable change is required.
