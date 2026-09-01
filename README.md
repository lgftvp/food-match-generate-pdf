# Shopify Order PDF Lambda

AWS Lambda function that generates product label PDFs from Shopify orders. It authenticates through Shopify's OAuth 2.0 client credentials grant, fetches orders with the Admin GraphQL API, generates the PDF in memory with `pdf-lib`, and returns it base64-encoded. No PDF files are stored.

## Requirements

- Node.js 22 or newer
- pnpm
- A Shopify app with the required order, customer, and product read scopes

## Installation

```bash
pnpm install
cp .env.example .env
```

Fill in the Shopify credentials in `.env` before invoking the Lambda locally.

## Environment variables

| Variable | Required | Default | Description |
|---|---:|---|---|
| `SHOPIFY_STORE_DOMAIN` | Yes | — | Shopify domain such as `store.myshopify.com` |
| `SHOPIFY_CLIENT_ID` | Yes | — | Shopify app client ID |
| `SHOPIFY_CLIENT_SECRET` | Yes | — | Shopify app client secret |
| `SHOPIFY_API_VERSION` | No | `2026-01` | Shopify Admin API version |
| `ALLOWED_VARIANT_NAMES` | No | `12 oz,4 oz,2 oz` | Comma-separated variant names eligible for labels |
| `COMPANY_LOGO_PATH` | No | `assets/company-logo.png` | Logo embedded in each PDF card |

### Variant label eligibility

Only order line items whose selected Shopify variant title appears in `ALLOWED_VARIANT_NAMES` receive a label. Matching removes whitespace and ignores letter case on both configured values and Shopify titles. Empty comma-separated entries are ignored.

For example, these values are equivalent:

- `12 oz`
- `12oz`
- ` 12 OZ `

If `ALLOWED_VARIANT_NAMES` is absent or contains only whitespace and commas, the function uses `12 oz,4 oz,2 oz`. By default, variants such as `Unit` and `Case` do not receive labels.

The function generates one label per originally ordered unit for each eligible line item. For example, an eligible line item with `quantity: 6` produces six labels. Labels continue across PDF pages at 14 labels per page without adding a trailing blank page. If no line items are eligible, the function preserves the existing successful one-page blank PDF response.

## Event format

Direct Lambda invocations and API Gateway proxy events accept the same payload:

```json
{
  "orderIds": ["gid://shopify/Order/123456789"]
}
```

## Response

Successful requests return an AWS Lambda proxy response with:

- Status `200`
- Content type `application/pdf`
- A base64-encoded PDF body
- `isBase64Encoded: true`

Invalid input returns `400`, a missing order returns `404`, and unexpected failures return `500` as JSON responses.

## Local development

```bash
pnpm invoke
```

The command invokes `index.handler` through `node-lambda` using `event.json` and `.env`. This project does not run a local HTTP server.

## Packaging and deployment

```bash
pnpm package
pnpm deploy
```

Configure API Gateway separately when an HTTP endpoint is required. Ensure the deployed Lambda environment includes the Shopify credentials and any custom `ALLOWED_VARIANT_NAMES` value.

## Project structure

```text
index.js                     Lambda entry point
assets/company-logo.png      Default label logo
src/handler/handler.js       Request orchestration
src/services/shopifyService.js
                             Shopify authentication and GraphQL order retrieval
src/services/pdfService.js   Label selection, layout, and PDF generation
src/utils/                   Validation, responses, and typed errors
openspec/                    Change specifications and implementation plans
```
