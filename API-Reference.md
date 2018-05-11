- Public endpoints accept `GET` requests.

- Parameters should be sent as a URL-encoded query string.

Currency List
-------------

```
GET /rest/v1/currencies
```

- Parameters: None

- Response:

```
currencies          array(object)       Currency list
  symbol            string              Currency symbol
  min_deposit_quantity
                    double              Minimum deposit quantity
  min_withdraw_quantity
                    double              Minimux withdraw quantity (including fee)
  withdraw_flat_fee double              Withdraw fee
  status            string              Wallet service status, value range:
                                            WORKING
                                            MAINTENANCE
```

Contract List
-------------

```
GET /rest/v1/contracts
```

- Parameters: None

- Response:

```
contracts           array(object)       Contract list
  symbol            string              Contract symbol
  currency          string              The pricing currency
  commodity         string              The traded currency
  price_tick        double              Minimum price change unit
  lot_size          double              Minimum order quantity unit
  taker_fee_ratio   double              Taker trade fee
  maker_fee_ratio   double              Maker trade fee
```

Price Ticker
------------

```
GET /rest/v1/ticker
```

- Parameters:

```
symbol              string              Contract symbol
```

- Response:

```
timestamp           int                 Timestamp
last                double              Last price
bid                 double              Bid price
ask                 double              Ask price
```

All Price Ticker
----------------

```
GET /rest/v1/all_ticker
```

- Parameters: None

- Response:

Each key of the response JSON object is a contract symbol, and the
corresponding value is that contract's ticker in the same format as
the ``` GET /rest/v1/ticker ``` endpoint.

Depth
-----

```
GET /rest/v1/depth
```

- Parameters:

```
symbol              string              Contract symbol
```

- Response:

```
timestamp           int                 Timestamp
last                double              Last price
bids                array(list)         Bid price levels, each item is a (price, quantity) tuple
asks                array(list)         Ask price levels, each item is a (price, quantity) tuple
```

Recent Trades
-------------

```
GET /rest/v1/trades
```

- Parameters:

```
symbol              string              Contract symbol
limit               int                 Optional, default: 200, max: 200
                                        Return at least ```limit``` trades
after               string              Optional, default: ''
                                        Only returns trades after the one with uuid ```after```
```

- Response:

```
trades              array(object)       Trade list
  uuid              string              Trade UUID
  timestamp         int                 Trade timestamp
  side              string              Taker order side, value range: BUY, SELL
  price             double              Price
  volume            double              Volume
```

Authenticated Endpoints
=======================

Place Order
-----------

```
POST /rest/v1/place
```

- Parameters:

```
contract            string              Contract symbol
price               string              Price
quantity            string              Quantity
side                string              Side, value range: BUY, SELL
```

- Response:

```
uuid                string              Order UUID
contract            string              Contract symbol
price               double              Price
quantity            double              Quantity
side                string              Side, value range: BUY, SELL
```

Cancel Order
------------

```
POST /rest/v1/cancel
```

- Parameters:

```
contract            string              Contract symbol
uuid                string              Order UUID
```

- Response: None

Order Status
------------

```
POST /rest/v1/order_status
```

- Parameters:

```
uuid                string              Order UUID
```

- Response:

```
uuid                string              Order UUID
contract            string              Contract symbol
status              string              Order status, value range:
                                            QUEUEING
                                            PARTIAL_FILLED
                                            FILLED
                                            CANCELED
side                string              Side, value range: BUY, SELL
price               double              Price
quantity            double              Quantity
unfilled            double              Unfilled quantity
timestamp           int                 Timestamp when the order is placed
```

Active orders
-------------

```
POST /rest/v1/active_orders
```

- Parameters: None

- Response:

```
orders              array(object)       Order list
  uuid              string              Order UUID
  contract          string              Contract symbol
  status            string              Order status, value range:
                                            QUEUEING
                                            PARTIAL_FILLED
  side              string              Side, value range: BUY, SELL
  price             double              Price
  quantity          double              Quantity
  unfilled          double              Unfilled quantity
  timestamp         int                 Timestamp when the order is placed
```

Balance
-------

```
POST /rest/v1/balance
```

- Parameters: None

- Response:

```
balance             array(object)       Balance list
  currency          string              Currency symbol
  available         double              Available quantity
  frozen            double              Frozen quantity (frozen by order and withdraw)
```
