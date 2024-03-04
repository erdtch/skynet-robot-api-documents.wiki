# Cancel Order

---

Cancel placed order.

## URL

`https://trade.erd.ai/robot/api/v1/cancelOrder/<brokerCode>`

## Method:

`POST`

## Required:

Header : `X-API-KEY: <XXXXXX>` , `Content-Type: application/json`

## Payload

- `accountNo` : your account number
- `orderNo` : Order number that you want to cancel
- `symbol` : product symbol
- `side` : B, S
- `priceType` :
  - _ATO_
  - _ATC_
  - _LIMIT_
  - _MP_
  - _MP-MKT_
  - _MP-MTL_

## Sample Payload

```
{
   "accountNo":"1234567-8",
   "orderNo":"4867",
   "symbol":"MINT",
   "side":"B",
   "priceType":"LIMIT"
}
```

## Success Response:

- **Code:** 200

  **Content:**

```
{
   "status":"T",
   "message":"Success",
   "data":{
      "orderNo":"4867"
   }
}
```

## Error Response:

- **Code:** 200

  **Content:**

```
{
    "status": "F",
    "message": "Account not found",
    "data": {}
}
```

OR

- **Code:** 200

  **Content:**

```
{
    "status": "F",
    "message": "QWERD is unavailable to trade with this account type.",
    "data": {}
}
```
