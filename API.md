
# Premio Stage API Documentation

Version: 1.4

Date: 2022/07/01

## Changelog

### 1.4
2022/07/01
 - Added `token` field to `reward_create` response
 - Added Reward QR code documentation 
 
### 1.3
2021/07/19
 - Added reward section
 - Moved `payment_create` to reward section (renamed to `reward_create`

### 1.2
2021/04/39
 - Added `payment_create` to general section

## API Authorization

Certain API endpoints require signing with the API secret.

Authorization is achieved with an HMAC SHA256 signature.

1. For the message use the ASCII bytes representation of:
	a) REST requests: the request body
	b) Websocket connection: the nonce as a string
2. Compute the HMAC SHA256 of the message using the ASCII bytes representation of the api secret
   `signature = HmacSha256(api_secret, message)`
3. Convert the signature into a base64 string
   `signature = base64.b64encode(signature)`
4. Provide the signature:
	a) REST requests: in the header `X-Signature`
	b) Websocket connection: the `signature` field of the `auth` event

## HTTP REST

All endpoints are POST (unless otherwise specified) with both request and response of type `application/json`

Financial numbers are always an integer and represent one "cent" (1/100) of a token.

### HTTP 400 responses:
The body of the response describes the error:
   * "authentication failed": The authentication failed
   * "old nonce": An old nonce was used
   * "invalid json": the request body was not valid JSON
   * "'\<PARAM\>' not found": the named parameter was not found in the request
   * "invalid email": The email parameter is invalid
   * "empty password": The password parameter is empty
   * "photo data too large": The photo data parameter is too large
   * "not found": The requested object is not found
   * "not created": The requested object is not (yet) created
   * "expired": The request has expired
   * "internal error": An internal error occurred

## Premio Pay

### QR Codes

#### Payment
The mobile payment app can scan QR codes in order to quickly collect all the details of a requested payment

The payment QR code has the following format:
`premio<VENDOR_SUFFIX>://<EMAIL>?amount=<AMOUNT_CENTS>&attachment=<ATTACHMENT>`

   * VENDOR_SUFFIX: A specific suffix to denote the type of payment
   * EMAIL: The payment recipient
   * AMOUNT: The amount of the token in 'cents' (1/100) to send in the transaction
   * ATTACHMENT: A text field for any transaction metadata

Example:
`premiocoffeecoins://daniel@coffeecoin.com?amount=560&attachment=INV474263`

#### Reward
The mobile payment app can scan QR codes in order to claim rewards. Generally the reward link is sent to the user so they can click the link on mobile or scan the QR code displayed at the link location but the caller of the `reward/reward_create` API can also create the same reward QR code if they want to show it on a different media.

The reward QR code has the following format:
`premiostage<VENDOR_SUFFIX>://<SERVER>/claim_payment/<REWARD_TOKEN>?scheme=https`

   * VENDOR_SUFFIX: A specific suffix to denote the type of reward
   * SERVER: The Premio Stage server host
   * REWARD_TOKEN: The unique reward code

Example:
`premiostagecoffeecoins://coffee.zap.me/claim_payment/84e53528bb9ab135?scheme=https`

### Public API Endpoints

#### Endpoint: “paydb/user_register”

Used by an application to create an account for a user.

Request fields:
   * “email” (string): The email address of the account to create
   * “password” (string): The password of the account to create
   * “first_name” (string): The users first name
   * “last_name” (string): The users last name
   * “photo” (string): The users photo data (base64 encoded if type is 'raster')
   * “photo_type” (string): The photo data type ('raster' or 'svg')

#### Endpoint: “paydb/api_key_create”

Used to create an API KEY for the user

Request fields:
   * “email” (string): The email address of the account to create an API KEY for
   * “password” (string): The password of the account to create an API KEY for
   * “device_name” (string): The device name of the API KEY to attach to the account

Response fields:
   * "token" (string): The API KEY token
   * "secret" (string): The API KEY secret
   * "device_name" (string): The API KEY device name
   * "expiry" (int): The API KEY expiry (unix timestamp)

#### Endpoint: “paydb/api_key_request”

Used to request an API KEY for the user

Request fields:
   * “email” (string): The email address of the account to create an API KEY for
   * “device_name” (string): The device name of the API KEY to attach to the account

Response fields:
   * "token" (string): The API KEY request token

#### Endpoint: “paydb/api_key_claim”

Used to claim a requested API KEY once the user has confirmed the request 

Request fields:
   * “token” (string): The API KEY request token

Response fields:
   * "token" (string): The API KEY token
   * "secret" (string): The API KEY secret
   * "device_name" (string): The API KEY device name
   * "expiry" (int): The API KEY expiry (unix timestamp)

### Private API Endpoints

#### Endpoint: “paydb/user_info”

Used to retrieve the account information for a user

_Requires authorisation_

Request fields:
   * “api_key” (string): The API KEY token
   * “nonce” (int): The request nonce
   * “email” (string): The email of the user to request (use NULL or empty string to query the current user)

Response fields:
   * "email" (string): The email of the user queried
   * "balance" (int): The balance of the user (-1 if not authorized to view)
   * "photo" (string): The profile image data
   * "photo_type" (string): The profile image data type ('raster' or 'svg')
   * "roles" (array<string>): The list of roles the user has (empty if not authorized to view)
   * "permissions" (array<string>): The list of permissions the user has (empty if not authorized to view)

#### Endpoint: “paydb/user_transactions”

View user transactions

_Requires authorisation_

Request fields:
   * “api_key” (string): The API KEY token
   * “nonce” (int): The request nonce
   * “offset” (int): The offset
   * “limit” (int): The limit (max 1000)

Response fields:
   * “txs” (array): An array of transaction objects
      * “token” (string):
      * “timestamp” (int):
      * “action” (string):
      * “sender” (string):
      * “recipient” (string):
      * “amount” (int):
      * “attachment” (string):

#### Endpoint: “paydb/transaction_create”

Create a transaction

_Requires authorisation_

Request fields:
   * “api_key” (string): The API KEY token
   * “nonce” (int): The request nonce
   * “action” (string): The transaction action
   * “recipient” (string): The transaction recipient
   * “amount” (int): The transaction amount
   * “attachment” (string): The transaction attachment

Response fields:
   * “tx” (object): The created transaction
      * “token” (string):
      * “timestamp” (int):
      * “action” (string):
      * “sender” (string):
      * “recipient” (string):
      * “amount” (int):
      * “attachment” (string):

#### Endpoint: “paydb/transaction_info”

Query a transaction

_Requires authorisation_

Request fields:
   * “api_key” (string): The API KEY token
   * “nonce” (int): The request nonce
   * “token” (string): The transaction token

Response fields:
   * “tx” (object): The queried transaction
      * “token” (string):
      * “timestamp” (int):
      * “action” (string):
      * “sender” (string):
      * “recipient” (string):
      * “amount” (int):
      * “attachment” (string):

## Websocket

The websocket communication uses the `socket.io` protocol (https://socket.io/) 

 1. Connect to the `/paydb` namespace
 2. Emit an `auth` event with a JSON object having the following fields:
     * "signature" (string): The HMAC SHA256 signature
      * "api_key" (string): The API KEY token
      * "nonce" (int): The request nonce
 3. If authentication is valid you will receive an `info` event confirming it.
 4. You will now receive `tx` events whenever there is a transaction created that effects your account, the `tx` event will have a JSON object the following fields:
      * “token” (string):
      * “timestamp” (int):
      * “action” (string):
      * “sender” (string):
      * “recipient” (string):
      * “amount” (int):
      * “attachment” (string):

```mermaid
sequenceDiagram
Client ->> Server: Connect websocket
Server -->> Client: 'connect' event
Client ->> Server: emit 'auth'
Server -->> Client: 'info' event ("authenticated!")
Note right of Server: Client is now connected<br> and authenticated such<br> that it will recieve 'tx' events
Server -->> Client: 'tx' event
```

## Reward

### Private API Endpoints

#### Endpoint: “reward/reward_create”

Used to create a token reward link. The user must have the `admin` or `authorizer` role.

The “recipient” field must be a valid email or mobile number in order for the reward to be able to be claimed.

_Requires authorisation_

Request fields:
   * “api_key” (string): The API KEY token
   * “nonce” (int): The request nonce 
   * “reason” (string): The reason for the token distribution
   * “category” (string): The category to apply
   * “recipient” (string): The email or mobile number of the recipient
   * “amount” (int): The amount (cents) to send
   * “message” (int): The message to show to the recipient

Response fields:
   * "proposal" (object): The payment proposal
      * "reason" (string):
      * "category" (string):
      * "status" (string):
    * "payment" (object):
       * "token" (string)
       * "amount" (int):
       * "email" (string):
       * "mobile" (string):
       * "message" (string):
       * "status" (string):

#### Endpoint: “reward/referral_config”

Used to get the current configuration of referrals.

_Requires authorisation_

Request fields:
   * “api_key” (string): The API KEY token
   * “nonce” (int): The request nonce 

Response fields:
   * "reward_sender_type" (string): Always is`fixed`
   * "reward_sender" (int): The fixed token reward
   * "reward_recipient_type" (string): One of `fixed` or `percent`
   * "reward_recipient" (int): The fixed token reward (`fixed`) or the percent discount (`percent`)
   * "recipient_min_spend" (int): The minimum the recipient must spend to activate the referral reward
   * "spend_asset" (string): The asset to denominate the minimum spend amount (eg `NZD`)
   
#### Endpoint: “reward/referral_create”

Used to create a referral.

_Requires authorisation_

Request fields:
   * “api_key” (string): The API KEY token
   * “nonce” (int): The request nonce
   * "recipient" (string): The recipient of the referral (must not be a current user)

#### Endpoint: “reward/referral_remind”

Used to remind a recipient of their pending referral reward.

_Requires authorisation_

Request fields:
   * “api_key” (string): The API KEY token
   * “nonce” (int): The request nonce
   * "token" (string): The unique token of the referral
 
#### Endpoint: “reward/referral_list”

Get the users list of sent referrals.

_Requires authorisation_

Request fields:
   * “api_key” (string): The API KEY token
   * “nonce” (int): The request nonce 

Response fields:
* “refs” (array): An array of referral objects
      * “token” (string):
      * “date” (string):
      * “recipient” (string):
      * “reward_sender_type” (string):
      * “reward_sender” (int):
      * “reward_recipient_type” (string):
      * “reward_recipient” (int):
      * "recipient_min_spend" (int):
      * "status" (string):
 
#### Endpoint: “reward/referral_validate”

Used by a merchant to validate a referral. The user must have the `admin` or `referral_claimer` role.

_Requires authorisation_

Request fields:
   * “api_key” (string): The API KEY token
   * “nonce” (int): The request nonce
   * "token" (string): The referral token

Response fields:
* “referral” (object):
      * “token” (string):
      * “date” (string):
      * “recipient” (string):
      * “reward_sender_type” (string):
      * “reward_sender” (int):
      * “reward_recipient_type” (string):
      * “reward_recipient” (int):
      * "recipient_min_spend" (int):
      * "status" (string):
   
#### Endpoint: “reward/referral_claim”

Used by a merchant to claim a referral when it has confirmed the recipient has made a purchase which meets the referral parameters. The user must have the `admin` or `referral_claimer` role. Once a referral is claimed any fixed token rewards are sent.

_Requires authorisation_

Request fields:
   * “api_key” (string): The API KEY token
   * “nonce” (int): The request nonce
   * "token" (string): The referral token

Response fields:
* “referral” (object):
      * “token” (string):
      * “date” (string):
      * “recipient” (string):
      * “reward_sender_type” (string):
      * “reward_sender” (int):
      * “reward_recipient_type” (string):
      * “reward_recipient” (int):
      * "recipient_min_spend" (int):
      * "status" (string):
