# Paystack Skills Collection

A comprehensive collection of modular AI agent skills for integrating [Paystack](https://paystack.com) payments into TypeScript/JavaScript applications.

Each skill covers a specific part of the Paystack API, making it easy to install only what you need.

## Installation

Install individual skills with the `skills` CLI:

```bash
# Install all skills at once
npx skills add rexedge/paystack --all

# Install a specific skill
npx skills add rexedge/paystack -s paystack-transactions

# Install multiple specific skills
npx skills add rexedge/paystack -s paystack-setup paystack-webhooks paystack-charges
```

## Available Skills

| Skill | Description |
| --- | --- |
| [paystack-setup](skills/paystack-setup/) | API client setup, environment config, TypeScript helpers |
| [paystack-transactions](skills/paystack-transactions/) | Initialize, verify, list, fetch, charge authorizations, export |
| [paystack-webhooks](skills/paystack-webhooks/) | Webhook signature validation, event handling, IP whitelisting |
| [paystack-charges](skills/paystack-charges/) | Direct Charge API — card, bank, USSD, mobile money |
| [paystack-customers](skills/paystack-customers/) | Customer management, validation, risk actions |
| [paystack-plans](skills/paystack-plans/) | Payment plan creation and management |
| [paystack-subscriptions](skills/paystack-subscriptions/) | Subscription lifecycle management |
| [paystack-transfers](skills/paystack-transfers/) | Single and bulk money transfers |
| [paystack-transfer-recipients](skills/paystack-transfer-recipients/) | Transfer recipient/beneficiary management |
| [paystack-refunds](skills/paystack-refunds/) | Transaction refunds |
| [paystack-dedicated-accounts](skills/paystack-dedicated-accounts/) | Dedicated Virtual Accounts (DVA) |
| [paystack-subaccounts](skills/paystack-subaccounts/) | Subaccount management for split payments |
| [paystack-splits](skills/paystack-splits/) | Transaction split configurations |
| [paystack-payment-pages](skills/paystack-payment-pages/) | Hosted payment page management |
| [paystack-disputes](skills/paystack-disputes/) | Dispute/chargeback management |
| [paystack-settlements](skills/paystack-settlements/) | Settlement tracking |
| [paystack-verification](skills/paystack-verification/) | Bank account and card BIN verification |
| [paystack-payment-requests](skills/paystack-payment-requests/) | Invoice/payment request management |
| [paystack-products](skills/paystack-products/) | Product catalog management |
| [paystack-terminal](skills/paystack-terminal/) | Paystack Terminal (POS) integration |
| [paystack-apple-pay](skills/paystack-apple-pay/) | Apple Pay domain registration |
| [paystack-integration](skills/paystack-integration/) | Integration settings management |
| [paystack-miscellaneous](skills/paystack-miscellaneous/) | Banks list, countries, states (AVS) |
| [paystack-testing](skills/paystack-testing/) | Test mode setup, test cards, webhook testing, integration tests |

## Paystack API Fundamentals

| Property | Value |
| --- | --- |
| Base URL | `https://api.paystack.co` |
| Auth Header | `Authorization: Bearer SECRET_KEY` |
| Content Type | `application/json` |
| Amount Unit | Subunit of currency (kobo for NGN, pesewas for GHS, cents for USD/ZAR/KES) |
| Amount Conversion | Multiply display amount by 100 |

## License

MIT
