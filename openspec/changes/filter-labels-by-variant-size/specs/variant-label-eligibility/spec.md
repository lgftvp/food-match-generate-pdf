## Purpose

Define the selected Shopify variant sizes that qualify an order line item for PDF label generation while preserving existing output behavior.

## ADDED Requirements

### Requirement: Labels are limited to configured variant names
The system SHALL generate a label only when the selected variant title matches a name in the effective `ALLOWED_VARIANT_NAMES` allowlist after removing whitespace and normalizing letter case.

#### Scenario: Configured variant names are included
- **WHEN** `ALLOWED_VARIANT_NAMES` is `12 oz,4 oz,2 oz` and an order contains line items with those selected variant titles
- **THEN** the generated PDF contains one label for each of those line items

#### Scenario: Configured names and selected titles are normalized
- **WHEN** `ALLOWED_VARIANT_NAMES` contains ` 12 OZ , 4 oz, ,2 OZ ` and an order line item has the selected variant title `12oz`
- **THEN** letter case and whitespace are ignored, empty configured entries are discarded, and the line item is eligible for label generation

#### Scenario: Unit and Case variants are excluded by the default allowlist
- **WHEN** the effective allowlist uses its default and an order contains line items with selected variant titles `Unit` or `Case`
- **THEN** the generated PDF contains no labels for those line items

#### Scenario: Unconfigured title is excluded
- **WHEN** an order line item has a selected variant title that is not in the effective allowlist, including `8 oz` under the default configuration
- **THEN** the generated PDF contains no label for that line item

#### Scenario: Missing selected variant is excluded
- **WHEN** an order line item has no available selected variant title
- **THEN** the generated PDF contains no label for that line item

### Requirement: Approved names have a backward-compatible default
The system SHALL use `12 oz`, `4 oz`, and `2 oz` as the effective allowed variant names when `ALLOWED_VARIANT_NAMES` is absent or contains no non-empty comma-separated entries.

#### Scenario: Environment variable is absent
- **WHEN** `ALLOWED_VARIANT_NAMES` is not configured
- **THEN** the effective allowlist contains `12 oz`, `4 oz`, and `2 oz`

#### Scenario: Environment variable contains only empty entries
- **WHEN** `ALLOWED_VARIANT_NAMES` contains only whitespace and commas
- **THEN** the effective allowlist contains `12 oz`, `4 oz`, and `2 oz`

### Requirement: Eligibility is applied to every requested order
The system SHALL apply the same variant-title eligibility rule to every line item from every order included in the request before laying out PDF labels.

#### Scenario: Mixed eligible and ineligible items across orders
- **WHEN** a request contains multiple orders with both approved sample-size variants and ineligible variants
- **THEN** the generated PDF contains labels only for approved line items across all requested orders

### Requirement: Label count remains based on eligible line items
The system SHALL generate one label per eligible order line item regardless of the line item's ordered quantity.

#### Scenario: Eligible line item has quantity greater than one
- **WHEN** an eligible line item has an ordered quantity greater than one
- **THEN** the generated PDF contains exactly one label for that line item

### Requirement: No eligible items preserve successful PDF output
The system SHALL preserve the existing successful blank PDF response when filtering leaves no eligible line items.

#### Scenario: Order contains only ineligible variants
- **WHEN** all requested line items have titles outside the effective allowlist or are missing a selected variant title
- **THEN** the system returns a successful PDF response containing the existing blank page output
