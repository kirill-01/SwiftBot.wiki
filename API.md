# SWIFT.bot API

## Exchange RPC
Unified procedures to call exchange API methods
### Trading
Working with orders
#### Get order information
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Create new order
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Cancel active order
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Get active orders list
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Get trade history
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Get trading fee
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

### Finances
Account balances, deposits and withdrawals
#### Get balances
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Get deposits history
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Get deposit address
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Get withdraws history
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Create new withdrawal
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

### Public
Public exchange data
#### Get currencies
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Get markets
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Get orderbooks
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---


## System RPC
Internal system and modules procedures
### Service
#### Execute command on host
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Send android notification
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Add android user tag
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Add exchange API method status
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Get exchange API states and stats
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

### Logger
Working with logs and errors
#### Get latests logs and errors records
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Add error record
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Add log record
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

### Balances
Balances module
#### Get balances information
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Get balances history
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

### Orders
Orders module
#### Get active orders
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Get orders history
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Get trading summary
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

### Orderbooks
#### Get records
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

## Modules
### Get status
### Commands
#### Start module
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Pause module
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Restart module
***swiftbot.api.rpc.vla***

Params (JSON object)

| Name | Type | Required | Default |
| --- | --- | --- | --- |
| **async_uuid** | uint64 | yes |  |
| **remote_id** | string | yes |  |

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Response example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---


### Events topics
#### Balances events
***swiftbot.api.rpc.vla***

##### Response data (JSON object)

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Message example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Orders events

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Message example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### System events

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Message example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

### System topics
#### Watchdog

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Message example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

### Logger topics
#### Logs
#### Errors

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Message example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

#### Orderbooks

| Name | Description | Possible values | Default |
| --- | --- | --- | --- |
| **success** | Request result | true, false |  |
| **async_uuid** | Assigned unique request id | uint64 value |  |
| **remote_id** | Exchange assigned order id |  |  |
| **local_id** | Internal assigned unique id | |  |
| **status** | 0-4 | <ul ><li>0 - New order</li><li>1 - Active order</li><li>2 - Closed order (completed)</li><li>3 - Canceled order ( Partial filled )</li><li>4 - Failed order</li></ul> |  |
| **created_at** | Order creation timestamp | unix timestamp |  |
| **exchange_id** | Parent exchange id | int32 |  |


***Message example***
```json5
{
  "success": true,
  "async_uuid": "1234565768768",
  "remote_id": "REMOTE_ID_OF_ORDER",
  "local_id": "LOCAL_ASSIGNED_ORDERID",
  "status": "0",
  "created_at": "TIMESTAMP",
  "exchange_id": "1"
}
```

---

