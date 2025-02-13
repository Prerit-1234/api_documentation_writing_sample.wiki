This is the technical writing portfolio of Prerit Tomar.

# Samples Stripe API Documentation
## Introduction
 -> what is Stripe; What's this API all about; Use this API for .... finance management of online stores...
## How to connect to the Stripe API
To connect to the Stripe API, you need to use the https://api.stripe.com base URL.
You also need to register for an account on stripe.com, to able to get full access...

## How to authenticate to the Stripe API
go there... do that... obtain the API key
Stripe API support the following types of authentication
- bearer token...
give an example of how it may look like:
"Authorization: Bearer sk_test_51QrwFpKTvXlAbfdlKJiWAN3RM0N1T8GFJrIIte97k6suV8Dd5lQs1pfL4TPoaYJD2umNxnL4Ooh7JlveZydpT0dA00pMySVWrs"

## Request and Responses of the Stripe API

What are the requests you can use...
What can you expect as a response...

1. 200 OK....
1. 400 Bad Request...

## Functionality
What can one do using Stripe API?

As a developer using the Stripe API you can:
- Check balance of your credit card
### Balance
You can use the balance request to find out what's the amount available on a credit card

`GET` operation is possible only for this request!
End-point for this request:

`{{baseUrl}}/v1/balance`

####Responses

Responses will return standard codes.

Response Code `200: OK`

`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ]
}`


####Parameters: 

`Parameter1`: this is when you should use it; type; optional/mandatory; do we have prefixed values; enter an example...

Response Code: `400 Bad Request`

`{
    "error": {
        "code": "parameter_unknown",
        "doc_url": "https://stripe.com/docs/error-codes/parameter-unknown",
        "message": "Received unknown parameter: Parameter1",
        "param": "Parameter1",
        "request_log_url": "https://dashboard.stripe.com/test/logs/req_cIYKGHMN6CL6Tt?t=1739436771",
        "type": "invalid_request_error"
    }
}`