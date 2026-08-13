## Context

The Shopify order query already requests `lineItems.variant.title`, and `normalizeOrder()` stores it as `variantName`. PDF generation currently flattens every normalized line item in `getLineItemsByOrder()` and renders one product card for each flattened item. `buildOrdersPdf()` already creates a successful one-page blank PDF when the flattened item list is empty.

The eligibility rule affects only label generation. Shopify retrieval and the normalized order model should continue retaining all line items.

## Goals / Non-Goals

**Goals:**

- Apply a single environment-configured allowlist to printable line items before PDF layout.
- Provide a backward-compatible default when configuration is absent or empty.
- Make parsing and matching resilient to letter-case differences, whitespace differences, and empty comma-separated entries.
- Preserve current card count and empty-PDF behavior.

**Non-Goals:**

- Changing the Shopify GraphQL query, app scopes, or normalized order shape.
- Generating labels according to line-item quantity.
- Supporting aliases that differ by characters other than whitespace or letter case, such as `12-oz`.
- Adding line-item pagination or changing error response contracts.

## Decisions

### Filter at the PDF item-selection boundary

Filter normalized line items in `getLineItemsByOrder()` before order context is attached and before cards are laid out.

This keeps the Shopify service responsible for faithfully retrieving and normalizing order data while keeping the label-specific business rule in the PDF service. Filtering during normalization was rejected because it would discard valid order data for a presentation-specific rule. Filtering during card rendering was rejected because excluded items could still affect pagination and layout.

### Build the normalized-title allowlist from the environment

Read `ALLOWED_VARIANT_NAMES`, split it on commas, remove whitespace from each entry, normalize letter case, discard empty entries, and create a set for membership checks. If the variable is absent or parsing produces no names, build the set from the default `12 oz,4 oz,2 oz`. Compare selected variant titles using the same whitespace removal and case normalization. This makes values such as `12 oz`, `12oz`, and ` 12 OZ ` equivalent. Missing or non-string values are ineligible.

A source-code-only fixed set was rejected because operations must be able to adjust valid names without a code deployment. Making the variable required was rejected to preserve compatibility for existing deployments. An explicit denylist for `Unit` and `Case` was rejected because it would incorrectly allow future or malformed titles. Flexible parsing of weights was rejected because it could admit unintended variants.

### Reuse existing zero-item behavior

Allow the filtered item list to flow through the current empty-list branch in `buildOrdersPdf()`, which returns a successful one-page blank PDF.

Introducing a new error or informational PDF was rejected to preserve the Lambda response contract and the caller's current PDF handling.

## Risks / Trade-offs

- [A misconfigured allowlist can admit an unintended variant or exclude a valid one] → Document the variable and default clearly, normalize entries consistently, and validate deployment configuration.
- [Character differences beyond whitespace or case, such as `12-oz`, do not match] → Treat this as intentional strictness so normalization does not admit unrelated titles.
- [A blank PDF may not explain why no labels were produced] → Preserve compatibility for this change; a user-facing no-label message can be proposed separately if needed.

## Migration Plan

1. Add `ALLOWED_VARIANT_NAMES=12 oz,4 oz,2 oz` to the deployment configuration or rely on the same built-in default.
2. Deploy the filtering change without data migration or Shopify configuration changes.
3. Validate configured, default, mixed eligible/ineligible, and all-ineligible cases in the existing Lambda invocation flow.
4. Roll back by reverting the PDF item-selection filter; no stored data or external schema requires restoration.
