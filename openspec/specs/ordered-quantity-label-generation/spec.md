# ordered-quantity-label-generation Specification

## Purpose
Ensure each eligible Shopify order unit receives a printable product label while preserving variant eligibility and producing only the PDF pages required for those labels.
## Requirements
### Requirement: Label count follows originally ordered quantity
The system SHALL generate one label per originally ordered unit for each order line item that is eligible under the effective variant allowlist.

#### Scenario: Eligible line item has multiple ordered units
- **WHEN** an eligible line item has an ordered quantity of 6
- **THEN** the generated PDF contains exactly 6 labels for that line item

#### Scenario: Eligible quantities are accumulated across line items and orders
- **WHEN** a request contains eligible line items with ordered quantities of 2, 3, and 1 across one or more orders
- **THEN** the generated PDF contains exactly 6 labels for those line items

### Requirement: Variant eligibility precedes quantity expansion
The system SHALL apply the effective `ALLOWED_VARIANT_NAMES` rule to each line item before generating labels from its ordered quantity.

#### Scenario: Ineligible line item has multiple ordered units
- **WHEN** a line item has an ordered quantity of 6 but its selected variant title is not in the effective allowlist
- **THEN** the generated PDF contains no labels for that line item

#### Scenario: Eligible and ineligible quantities are mixed
- **WHEN** an eligible line item has an ordered quantity of 3 and an ineligible line item has an ordered quantity of 5
- **THEN** the generated PDF contains exactly 3 labels

### Requirement: PDF pagination contains no unnecessary trailing page
The system SHALL create only the pages required to contain all generated labels at the existing layout capacity of 14 labels per page.

#### Scenario: Label count exactly fills one page
- **WHEN** the generated label count is exactly 14
- **THEN** the PDF contains exactly one populated page and no trailing blank page

#### Scenario: Label count exceeds one page
- **WHEN** the generated label count is 15
- **THEN** the PDF contains exactly two pages and all 15 labels

#### Scenario: Label count exactly fills multiple pages
- **WHEN** the generated label count is exactly 28
- **THEN** the PDF contains exactly two populated pages and no trailing blank page

### Requirement: Empty eligible result preserves successful PDF output
The system SHALL preserve the existing successful one-page blank PDF response when no requested line items are eligible.

#### Scenario: No line items pass variant eligibility
- **WHEN** all requested line items are ineligible under the effective variant allowlist
- **THEN** the system returns a successful PDF containing the existing single blank page

