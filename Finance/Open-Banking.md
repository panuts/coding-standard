# Open Banking Standard

---

## Overview

Open Banking mandates that banks expose customer financial data and payment initiation capabilities via standardised, secure APIs to licensed third parties (TPPs).

| Region | Standard / Regulation | Body |
|--------|----------------------|------|
| Europe | PSD2 (Payment Services Directive 2) | European Commission |
| UK | UK Open Banking Standard (OBIE) | Open Banking Ltd |
| UK/EU API Profile | Berlin Group NextGenPSD2 | Berlin Group |
| USA | Financial Data Exchange (FDX) | FDX |
| Australia | Consumer Data Right (CDR) | ACCC |
| Brazil | Open Finance Brasil | Banco Central do Brasil |

---

## Third-Party Provider (TPP) Types

| Type | Acronym | What They Do |
|------|---------|-------------|
| Account Information Service Provider | AISP | Read account data, balances, transactions |
| Payment Initiation Service Provider | PISP | Initiate payments from customer accounts |
| Card-Based Payment Instrument Issuer | CBPII | Verify card funds availability |

---

## Security Profile — FAPI (Financial-grade API)

Open Banking uses **FAPI** (Financial-grade API) — a stricter OAuth 2.0 / OIDC profile.

### FAPI 1.0 Advanced Requirements

| Requirement | Standard OAuth 2.0 | FAPI 1.0 Advanced |
|-------------|-------------------|--------------------|
| PKCE | Recommended | **Required** |
| Pushed Authorization Requests (PAR) | Optional | **Required** |
| JWT-secured Authorization Requests (JAR) | Optional | **Required** |
| Request object signing | Optional | RS256 or PS256 **required** |
| Response type | `code` | `code` with JARM or `code id_token` |
| Token binding / sender-constrained | Optional | mTLS or DPoP **required** |
| Certificate type | Any TLS | eIDAS QWAC (EU) / OB transport cert (UK) |

### Pushed Authorization Request (PAR) Flow

```
1. TPP sends authorization request to PAR endpoint (server-to-server):
   POST /as/par
   Content-Type: application/x-www-form-urlencoded
   {
     client_id, response_type, scope, redirect_uri,
     code_challenge, code_challenge_method,
     request (signed JWT with all params)
   }
   → Response: { "request_uri": "urn:ietf:params:oauth:request_uri:abc123", "expires_in": 60 }

2. TPP redirects PSU to authorization endpoint with request_uri only:
   GET /authorize?client_id=xxx&request_uri=urn:ietf:params:oauth:request_uri:abc123

3. PSU authenticates + gives consent at bank (ASPSP)

4. Bank redirects to redirect_uri with code + state

5. TPP exchanges code for tokens (mTLS client authentication):
   POST /token
   {
     grant_type=authorization_code,
     code, redirect_uri, code_verifier, client_id
   }
   → { access_token, refresh_token, id_token, expires_in }
```

---

## Strong Customer Authentication (SCA)

SCA requires **at least two** of three factors:

| Factor | Examples |
|--------|---------|
| **Knowledge** (something you know) | Password, PIN, security question |
| **Possession** (something you have) | Mobile phone (OTP), hardware token, smartcard |
| **Inherence** (something you are) | Fingerprint, face recognition, voice |

### SCA Exemptions

| Exemption | Condition |
|-----------|-----------|
| Low-value transactions | ≤ €30 (EU) and cumulative ≤ €100 or ≤ 5 transactions |
| Trusted beneficiary | PSU has pre-approved the payee |
| Recurring transactions | Same amount, same payee, PSU pre-authorised |
| Corporate payments | Dedicated payment processes and protocols used |
| Transaction Risk Analysis (TRA) | Low fraud rate + low transaction value |

---

## Consent Management

Every Open Banking API access requires explicit PSU consent.

### Consent Lifecycle

```
AWAITING_AUTHORISATION → AUTHORISED → CONSUMED (one-time use)
                       → REJECTED
                       → REVOKED (by PSU at any time)
                       → EXPIRED (after consent expiry date)
```

### Consent Object (UK Open Banking)

```json
{
  "Data": {
    "ConsentId": "aac-1234-5678",
    "CreationDateTime": "2024-11-15T08:00:00Z",
    "Status": "AUTHORISED",
    "StatusUpdateDateTime": "2024-11-15T08:05:00Z",
    "ExpirationDateTime": "2025-11-15T08:00:00Z",
    "Permissions": [
      "ReadAccountsBasic",
      "ReadBalances",
      "ReadTransactionsCredits",
      "ReadTransactionsDebits"
    ]
  }
}
```

### Consent Permissions (AISP)

| Permission | Data Exposed |
|-----------|-------------|
| `ReadAccountsBasic` | Account ID, currency, account type |
| `ReadAccountsDetail` | Sort code, account number, IBAN |
| `ReadBalances` | Available balance, current balance |
| `ReadTransactionsBasic` | Amount, date, status |
| `ReadTransactionsDetail` | Full transaction details incl. merchant |
| `ReadTransactionsCredits` | Credit transactions only |
| `ReadTransactionsDebits` | Debit transactions only |

---

## API Endpoints

### Account Information (AISP)

```
GET  /accounts                           List all accounts
GET  /accounts/{AccountId}               Account details
GET  /accounts/{AccountId}/balances      Balances
GET  /accounts/{AccountId}/transactions  Transactions (paginated)
GET  /accounts/{AccountId}/beneficiaries Saved payees
GET  /accounts/{AccountId}/standing-orders
GET  /accounts/{AccountId}/direct-debits
```

### Payment Initiation (PISP)

```
POST /domestic-payment-consents          Create domestic payment consent
GET  /domestic-payment-consents/{ConsentId}
POST /domestic-payments                  Initiate payment (after consent authorised)
GET  /domestic-payments/{DomesticPaymentId}
GET  /domestic-payments/{DomesticPaymentId}/payment-details

POST /domestic-scheduled-payment-consents
POST /domestic-scheduled-payments
POST /international-payment-consents
POST /international-payments
```

---

## Payment Data Model (UK Open Banking)

### Domestic Payment Initiation

```json
{
  "Data": {
    "ConsentId": "pis-1234-5678",
    "Initiation": {
      "InstructionIdentification": "INSTR-001",
      "EndToEndIdentification": "E2E-001",
      "InstructedAmount": {
        "Amount": "150.00",
        "Currency": "GBP"
      },
      "CreditorAccount": {
        "SchemeName": "UK.OBIE.SortCodeAccountNumber",
        "Identification": "20000219876543",
        "Name": "Jane Smith"
      },
      "DebtorAccount": {
        "SchemeName": "UK.OBIE.SortCodeAccountNumber",
        "Identification": "20000212345678"
      },
      "RemittanceInformation": {
        "Unstructured": "Invoice 1234"
      }
    }
  },
  "Risk": {
    "PaymentContextCode": "EcommerceGoods",
    "MerchantCategoryCode": "5411",
    "MerchantCustomerIdentification": "CUST-001",
    "DeliveryAddress": { ... }
  }
}
```

---

## Transaction Data Model

```json
{
  "Data": {
    "Transaction": [
      {
        "AccountId": "22289",
        "TransactionId": "123",
        "TransactionReference": "REF-001",
        "Amount": {
          "Amount": "10.00",
          "Currency": "GBP"
        },
        "CreditDebitIndicator": "Credit",
        "Status": "Booked",
        "BookingDateTime": "2024-11-15T08:12:31Z",
        "ValueDateTime": "2024-11-15T08:12:31Z",
        "TransactionInformation": "Coffee Shop",
        "BankTransactionCode": {
          "Code": "ReceivedCreditTransfer",
          "SubCode": "DomesticCreditTransfer"
        },
        "ProprietaryBankTransactionCode": {
          "Code": "FPI",
          "Issuer": "Starling"
        },
        "Balance": {
          "Amount": { "Amount": "200.00", "Currency": "GBP" },
          "CreditDebitIndicator": "Credit",
          "Type": "InterimAvailable"
        },
        "MerchantDetails": {
          "MerchantName": "Pret A Manger",
          "MerchantCategoryCode": "5814"
        }
      }
    ]
  },
  "Meta": {
    "TotalPages": 10,
    "FirstAvailableDateTime": "2020-01-01T00:00:00Z",
    "LastAvailableDateTime": "2024-11-15T23:59:59Z"
  },
  "Links": {
    "Self": "https://api.bank.com/open-banking/v3.1/aisp/accounts/22289/transactions?page=1",
    "Next": "https://api.bank.com/open-banking/v3.1/aisp/accounts/22289/transactions?page=2"
  }
}
```

---

## Certificate Requirements

### EU (eIDAS)

| Certificate | Purpose |
|-------------|---------|
| **QWAC** (Qualified Website Authentication Certificate) | TLS / mTLS — identifies the TPP in transport |
| **QSEAL** (Qualified Electronic Seal Certificate) | Signs request payloads |

### UK Open Banking

| Certificate | Purpose |
|-------------|---------|
| OB Transport Certificate | mTLS — identifies the TPP |
| OB Signing Certificate | Signs JWTs / request objects |

Issued by: Open Banking Directory or a QTSP.

---

## Security Headers for Open Banking APIs

In addition to the [[../Common/Standard-Http-Headers|Standard HTTP Headers]], Open Banking requires:

```http
x-fapi-auth-date: Tue, 15 Nov 2024 08:00:00 UTC
x-fapi-customer-ip-address: 203.0.113.1
x-fapi-interaction-id: 93bac548-d2de-4546-b106-880a5018460d
x-customer-user-agent: Mozilla/5.0 ...
```

| Header | Required By | Purpose |
|--------|------------|---------|
| `x-fapi-interaction-id` | All requests | Correlation ID (UUID) for the interaction |
| `x-fapi-auth-date` | When PSU is present | Last time PSU authenticated |
| `x-fapi-customer-ip-address` | When PSU is present | PSU's IP (for fraud detection) |
| `x-customer-user-agent` | When PSU is present | PSU's user-agent |

---

## Error Format (UK Open Banking)

```json
{
  "Code": "400 BadRequest",
  "Id": "93bac548-d2de-4546-b106-880a5018460d",
  "Message": "There is something wrong with the request parameters provided",
  "Errors": [
    {
      "ErrorCode": "UK.OBIE.Field.Missing",
      "Message": "Initiation/InstructedAmount is missing",
      "Path": "Data.Initiation.InstructedAmount",
      "Url": "https://openbanking.org.uk/errors#UK.OBIE.Field.Missing"
    }
  ]
}
```

### Standard Error Codes

| Code | Meaning |
|------|---------|
| `UK.OBIE.Field.Missing` | Required field absent |
| `UK.OBIE.Field.Invalid` | Field value fails validation |
| `UK.OBIE.Unsupported.Scheme` | Account scheme not supported |
| `UK.OBIE.Rules.AfterCutOffDateTime` | Submission after payment cut-off |
| `UK.OBIE.Authorisation.Expired` | Consent has expired |
| `UK.OBIE.Header.Missing` | Required FAPI header absent |

---

## Rate Limiting

| Endpoint Type | Suggested Limit |
|--------------|----------------|
| Account information (AISP) | 300 calls / 5 minutes per TPP |
| Payment initiation (PISP) | 60 calls / minute per TPP |
| Token endpoint | 30 calls / minute per TPP |

Respect `Retry-After` headers when rate limited (HTTP 429).

---

## Related
- [[Financial-Transaction|Financial Transaction Standard]]
- [[Money-And-Currency|Money & Currency Handling]]
- [[../Security/Authentication-Patterns|Authentication Patterns]]
- [[../Security/Secure-API|Secure API Design]]
- [[../Common/Standard-Http-Headers|Standard HTTP Headers]]
