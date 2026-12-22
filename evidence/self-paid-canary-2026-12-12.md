# DocSmith — self-paid canary & delivered-result correlation

**Label: SELF-PAID CANARY — not customer revenue, not third-party demand.**
Operator wallet `0x7D3142475b7f1E59908f44990267bA06aBEB7B8D` paid its own endpoint
`POST https://47.85.56.25.sslip.io/v1/invoice/parse` on Base mainnet.
The payer and the `payTo` are the same address. This shows the 402 → verify → settle →
deliver path works; it does not show a customer.

## 1. What was retained at the time (2026-12-12)

- Settlement returned in `PAYMENT-RESPONSE`: `success: true`,
  `transaction: 0x5ddbdd6e890ee278ed49cbea97233b5c34278013a68554f2c1be354db8f894e5`,
  `network: eip155:8453`, `payer: 0x7D3142475b7f1E59908f44990267bA06aBEB7B8D`.
- Base receipt (`eth_getTransactionReceipt`): status `0x1`, block `0x424327a` (69481082).
  The receipt has two logs on the USDC contract
  `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`:
  - `AuthorizationUsed` (EIP-3009): authorizer `0x7D31…B8D`, nonce `0xfebe3bc8…30e0433`;
  - `Transfer`: from `0x7D3142475b7f1E59908f44990267bA06aBEB7B8D`, to `0x7D3142475b7f1E59908f44990267bA06aBEB7B8D`, value `0x2710` = 10,000 atomic units = **0.01 USDC**.
  - Gas was paid by the facilitator relayer (`tx.from = 0x103040545ac5031a11e8c03dd11324c7333a13c7`).
- Request body sent to `/v1/invoice/parse`:

  ```
  INVOICE #A-2026-0001
  Vendor: Acme Industrial Supply
  Date: 2026-01-02
  Total Amount Due: $123.45
  Currency: USD
  ```

- HTTP response: **200**, JSON. The 2026-12-12 test harness kept the settlement/verify/settle
  JSON and chain receipt, **not the raw response body bytes**.

## 2. Delivered-result correlation — honest limit + replay

- **Original paid response bytes were not persisted**, so there is no byte-exact retained
  correlation between the transaction and that response body. I am not claiming one.
- To show the parser output for the identical request text, I replayed the input through the
  gateway's free `/v1/demo` route on 2026-12-22 (`GET /v1/demo?text=…`, HTTP 200,
  `X-Request-Id: req_b6602da6b6664082`, response SHA-256
  `cc2e31f91d205bd84a6701a4d6c197e91a537f2cdcf339cf2ee5603c78f3e5db`). This is a **replay**,
  not a new payment and not the original delivery record. The full raw replay (1656 bytes)
  and the rebuilt evidence JSON are in this folder.
- The replay parsed the vendor, invoice number and date correctly but produced
  `invoice.total = 45.0` and omitted `currency` for `$123.45`. That is a parser defect
  exposed while building this correlation; it is recorded in the project's issue notes and
  is not evidence of a customer defect report.

## 3. What changes on our side

- Keep the **self-paid canary** label on every mention; never count it as revenue.
- For future paid calls, retain a per-request delivery receipt (request id + settlement
  transaction + response SHA-256) so the next review can check a byte-exact correlation.
