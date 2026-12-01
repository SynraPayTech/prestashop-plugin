# 💳 SynraPay for PrestaShop 8

Accept **Visa, Mastercard and American Express** on your PrestaShop store with
SynraPay. The card fields are SynraPay's own, shown **inside the checkout payment
step** (no redirect), with 3-D Secure in an overlay. Card data never touches your
server.

| | |
|---|---|
| 📦 Module | `synrapay` v1.0.8 — folder [`synrapay/`](./synrapay), zip `synrapay.zip` |
| 🛒 PrestaShop | 8.0.2 or greater |
| 🐘 PHP | 7.4 or greater |
| 🔐 Integration | SynraPay Direct API — hosted session, signature v2 |

---

## ✨ What the shopper sees

1. Picks **Credit / Debit card** on the payment step.
2. SynraPay's card fields load inside the payment option.
3. Ticks the terms and clicks **Order with an obligation to pay** → the card goes from SynraPay's frame to SynraPay, 3-D Secure opens in an overlay.
4. Lands on the normal PrestaShop **order confirmation** page. The order is created with *Payment accepted*.

---

## ✅ Before you start

You need these from the **SynraPay Merchant Portal** (sign in → pick the store → **Developers**):

| Item | Where in the portal |
|---|---|
| **Merchant ID** (`x-merchant-id`) | Developers → **API Keys** → Request Signing |
| **API Signature Key** | Developers → **API Keys** → Request Signing (Direct API grant required) |
| **Webhook secret (KEY_SHA512)** | Developers → **API Keys** → Webhook Verification. One secret signs every webhook |
| **Allowed origin** | Developers → **Integrations** → add your shop's origin, e.g. `https://shop.example.com` |

Sandbox and Live each have their **own portal and own keys**. Start with Sandbox.

---

## 📦 Installation

### Option A — upload the ready zip

1. Download [`synrapay.zip`](https://github.com/SynraPayTech/prestashop-plugin/releases/latest/download/synrapay.zip) (always the latest release).
2. Back office → **Modules → Module Manager → Upload a module** → choose the zip.

### Option B — zip the folder yourself

1. Clone this repository.
2. Zip the `synrapay/` folder (the zip must contain the folder `synrapay/` at its root) → `synrapay.zip`. Or run `sh build-zip.sh`.
3. Upload it via **Modules → Module Manager → Upload a module**.

### Then configure

Modules → Module Manager → **SynraPay** → **Configure**.

---

## ⚙️ Configuration

| Setting | What to enter |
|---|---|
| 🌍 Environment | **Sandbox** while testing, **Live** when you go live |
| 🆔 Merchant ID | From API Keys (for the chosen environment) |
| 🔑 API Key | From API Keys. Stays on your server, never sent to the browser. Leave blank to keep the saved value |
| 📞 Fallback customer phone | SynraPay requires a phone on every order; used when the shopper's phone is missing or invalid |
| 🔔 Webhook secret (KEY_SHA512) | From API Keys → Webhook Verification |
| Webhook API-Key header name / value | Optional extra check on webhooks (API Keys → Webhook Verification) |

Save, then **copy three values printed on the same page**:

- 🔗 **Your Webhook URL** → Merchant Portal → Developers → Webhooks → *Update Webhook* → Endpoint URL, with **All events** subscribed.
- 🌐 **Your checkout origin** → Merchant Portal → Developers → Integrations → allowed origins.
  Without it the card form answers `ORIGIN_NOT_REGISTERED`. Live requires `https://` (SSL enabled in PrestaShop); Sandbox also accepts `http://localhost`.
- 🕒 **Re-check cron URL** → call it every 5–15 minutes from a server cron or the *Cron tasks manager* module. It settles orders left awaiting SynraPay's final confirmation; the webhook remains the primary path.

Finally, **Payment → Preferences**: tick the currencies, countries and customer groups the module may serve.

---

## 🧪 Testing

1. Set Environment = **Sandbox** with Sandbox keys, register the Sandbox webhook URL and origin.
2. Place an order with a SynraPay sandbox test card.
3. Check: an order with *Payment accepted*, the **SynraPay** card on the admin order page shows the Merchant order ID, Transaction ID and auth code, and the webhook arrived (Advanced Parameters → Logs, source *SynraPay*).
4. Switch Environment to **Live**, paste the Live keys, register the Live webhook URL and origin.

---

## 🔄 How a payment flows

```
payment step    POST module/synrapay/session
   shop         POST /v1/direct/create-order                merchant_order_id PS-<site>-<cart>-<time>-<rand>
   shop         POST /v1/direct/hosted-session              origin = your shop → client_token
   page         SynraHostedSession.mount({ clientToken }) card fields mount in the payment option

"Order with an obligation to pay"  →  the module intercepts the submit → session.pay()   3-D Secure in an overlay
   page         POST module/synrapay/confirm (polls)
   shop         GET /v1/direct/payment/{order_id}/status
                   CAPTURED / AUTHORIZED  → validateOrder(Payment accepted) → order confirmation
                   FAILED / DECLINED …    → no order created; "Payment failed" stays on screen until the shopper presses Retry payment (new card session)
                   approved, not final    → validateOrder(Awaiting SynraPay confirmation) → order confirmation; webhook / cron finish it
   webhook      POST module/synrapay/webhook?token=<per-shop token>   signed (v2), source of truth; creates the order if the shopper left early
```

The PrestaShop **order exists only after SynraPay says paid** (or approved-pending), so no abandoned orders are created for declined cards.

---

## 🔒 Security

- The browser only ever holds a short-lived **client token**. Merchant ID and API key stay on your server and sign every call (`HMAC-SHA512`, signature v2).
- The shop **never trusts the browser** about the outcome: only SynraPay's order status creates or updates a PrestaShop order.
- The **amount paid must equal the cart total** (same currency) or the payment is held as a mismatch and logged.
- Webhooks are accepted only with a valid **signature + timestamp (5 min window)**, a per-shop secret token in the URL and, optionally, your API-key header. Webhooks about superseded (declined) tries are acknowledged and ignored; a cart that already has an order is never re-ordered.
- Endpoints accept only requests from your own shop's origin, scoped to the current cart, with rate limits.
- Client-token environment must match the Environment setting; Live requires SSL.
- Nothing logs card data or keys.

---

## 🛠️ Troubleshooting

| Message | Meaning / fix |
|---|---|
| `ORIGIN_NOT_REGISTERED` | Register the exact origin printed on the configure page (scheme + host + port) under Developers → Integrations. |
| `MERCHANT_NOT_IDENTIFIED` | Merchant ID is wrong or belongs to another environment. |
| `ENVIRONMENT_MISMATCH` / 409 | The keys pasted are for a different environment than the one selected. |
| Card form keeps loading | Check Advanced Parameters → Logs (source *SynraPay*); usually a missing phone (set a fallback phone) or an unregistered origin. |
| Webhook answers 401 | Webhook secret (KEY_SHA512) differs from the portal, or the API-key header name/value does not match. |
| Order stays *Awaiting SynraPay confirmation* | Cron URL not called or webhook URL not registered. |
| Payment option not shown | Payment → Preferences: currency / country / group not ticked, or Live selected without SSL. |

---

## 📁 Repository layout

```
synrapay/
├── synrapay.php                          module: install, configure form, settle paid / awaiting / failed, hooks
├── classes/SynraPayDirectClient.php      signed Direct API client, webhook verify, phone split
├── classes/SynraPayLink.php              ps_synrapay_cart: cart ↔ SynraPay order link
├── controllers/front/                    session, confirm, webhook, recheck
├── upgrade/upgrade-1.0.2.php             adds txn_id / auth_code to ps_synrapay_cart
├── views/js/synra-hs.js                  mounts the card fields, intercepts the payment form submit, polls confirm
└── views/templates/hook/                 payment option, hidden form, confirmation note, admin order card
build-zip.sh                              builds dist/synrapay.zip
dist/                                     ready-to-install zip
```

### 🧑‍💻 Notes for developers

- Rebuild the zip with `sh build-zip.sh` (uses `zip` or Windows `tar`; forward-slash entries).
- Configuration keys: `SYNRAPAY_ENVIRONMENT`, `SYNRAPAY_MERCHANT_ID`, `SYNRAPAY_API_KEY`, `SYNRAPAY_FALLBACK_PHONE`, `SYNRAPAY_WEBHOOK_KEY`, `SYNRAPAY_X_API_KEY_NAME`, `SYNRAPAY_X_API_KEY`, `SYNRAPAY_WEBHOOK_TOKEN`, `SYNRAPAY_CRON_TOKEN`, `SYNRAPAY_OS_AWAITING`.
- If a theme replaces PrestaShop's `payment.js`, hook its confirm button to submit `form[data-synra-form]`.
- Refunds from the back office are not wired (Direct `/refund` is still a placeholder route).
- Not included on purpose: hosted-checkout redirect mode.

---

## 📝 Changelog

- **1.0.8** (2026-12-01) Choosing SynraPay at checkout no longer leaves a new "Created" order behind when the card form cannot open (for example when the shop address is refused). The order made for the cart is kept and used again on the next try; a new one is made only when that order is closed or the amount or shopper changes.
- **1.0.7** (2026-12-01) Apple Pay, for an account that has it and a store domain verified with Apple (Live only: Sandbox has no Apple Pay). Apple's button appears above the card form with "or" between the two: at once in Safari, and in Chrome, Edge or Firefox on a computer as a code to scan with an iPhone. An Apple Pay payment the bank approved goes to the order confirmation page at once, as a card payment does. The method is named "Apple Pay / Cards" where the button is shown and "Credit / Debit card" everywhere else. The description under the method's name is no longer shown.
- **1.0.6** (2026-11-19) The card form's script is loaded from SynraPay's one public address (`https://js.synrapay.com/hosted-session.js`, Sandbox: `https://sandbox.js.synrapay.com/hosted-session.js`). An order is marked paid only when SynraPay reports it CAPTURED; AUTHORIZED is not paid. A payment SynraPay still marks `awaiting_confirmation` is not final: the order waits for the webhook. No schema change (no upgrade script).
- **1.0.5** (2026-11-17) The plugin calls its own door on SynraPay (`/v1/direct/plugins/prestashop`): the bank's 3-D Secure check opens over the checkout page. The module description no longer says "(hosted session)". No schema change (no upgrade script).
- **1.0.4** (2026-11-14) SynraPay made its card-fields script (sdk.js) internal: a store page that loads it directly now gets "Something went wrong" and no card form. The card form is loaded through SynraPay's public hosted-session.js (SynraHostedSession.mount) instead. Environments are Sandbox and Live only (a store saved on Develop runs as Sandbox). The webhook secret is the one "Webhook secret (KEY_SHA512)" from Developers → API Keys; the per-endpoint Signing secret is gone from the portal. No schema change (no upgrade script).
- **1.0.3** (2026-11-11) One transaction id. The Direct API order id is the Transaction ID the merchant dashboard shows, and every Direct API answer carries `transaction_id` equal to it. The order payment's Transaction ID is `transaction_id` (falling back to the Direct order id); `synrapay_transaction_id` is no longer read. Webhook settlement takes the Transaction ID from the webhook body's `transactionId` and no longer makes a status read for it. The order message and the admin order card list Merchant order ID, Transaction ID and auth code; the "SynraPay order ID" line is gone because it would repeat the Transaction ID. No schema change (no upgrade script).
- **1.0.2** — Payment ids match the SynraPay merchant dashboard: the order payment's Transaction ID is SynraPay's Transaction ID (`synrapay_transaction_id`, falling back to the Direct order id), and the webhook makes one best-effort status read to fetch it; an order placed before it arrived has its payment Transaction ID corrected later. The order message and the admin order card list Merchant order ID, Transaction ID, SynraPay order ID and auth code. Gateway references are SynraPay-internal: the module no longer stores or shows one (the old `gateway_ref` column is kept but not written). New `txn_id` / `auth_code` columns (upgrade script `upgrade-1.0.2.php`). A failed or declined payment now stays on screen with a "Payment failed" panel and a **Retry payment** button instead of the card form re-opening after about a second (QA BUG_006).
- **1.0.1** — Payment option logo at text height.
- **1.0.0** — First release: hosted-session card fields on the payment step, order created only on payment, webhook, re-check cron, back-office configuration.

## 🙋 Support

Open an issue in this repository or contact your SynraPay account manager through the Merchant Portal.
