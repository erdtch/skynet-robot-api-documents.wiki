# Place Order

---

Send place order to backend broker

## URL

`https://trade.erd.ai/robot/api/v1/placeOrder/<brokerCode>`

## Method:

`POST`

## Required

Header : `X-API-KEY: <XXXXXX>` , `Content-Type: application/json`

## Payload

- `accountNo` : your account number
- `symbol` : product symbol
- `position` : For stock product Buy > O, Sell > C
- `side` : Buy > B, Sell > S
- `volume` : trade volume
- `price` : trade price
- `priceType` :
  - _ATO_
  - _ATC_
  - _LIMIT_
  - _MP_
  - _MP-MKT_
  - _MP-MTL_
- `validityType`:
  - _GTA_
  - _DAY_
  - _AUTO-M_
  - _GTC_
  - _FOK_
  - _IOC_
  - _GTS_
  - _GTT_
- `pbVolume` : Iceburg volume
- `takeProfitPrice`
- `stopLossPrice`
- `note`
- `ttf`

## Sample Payload

```
{
   "accountNo":"1234567-8",
   "symbol":"PTT",
   "position":"O",
   "side":"B",
   "volume":100,
   "price":52.75,
   "priceType":"LIMIT",
   "validityType":"DAY",
   "takeProfitPrice":0,
   "stopLossPrice":0,
   "note":"",
   "pbVolume":"",
   "ttf":"NORMAL"
}
```

## Success Response:

- **Code:** 200

  **Content:**

```
{
    "status": "T",
    "message": "Success",
    "data": {
        "orderNo": "4823"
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
