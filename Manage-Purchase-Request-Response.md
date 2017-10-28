//set sessionId taken from response of SIGN_IN

# ADD_PURCHASE_ORDER_INFO
packetHeader:
```
{
   "action": "3004",
   "requestType": "3",
   "sessionId": "60813213-1de4-47c7-a47f-eba5679aff97"
}
```
packetBody:
```
{
   "entityPurchaseOrder": {
      "orderNo": "order1",
      "supplierUserId": 3
   },
   "products": [
      {
         "quantity": 100,
         "entityProduct": {
            "id": 1,
            "unitPrice": 500
         }
      },
      {
         "quantity": 150,
         "entityProduct": {
            "id": 2,
            "unitPrice": 600
         }
      }
   ]
}
```

# FETCH_PURCHASE_ORDER_INFO
packetHeader:
```
{
   "action": "2011",
   "requestType": "2",
   "sessionId": "d308b9c8-0848-459d-a0d0-0bff0da632b7"
}
```
packetBody:
```
{
   "entityPurchaseOrder": {
      "orderNo": "order1"
   }
}
```

# FETCH_PURCHASE_ORDERS
packetHeader:
```
{
   "action": "2012",
   "requestType": "2",
   "sessionId": "cfc01815-d997-4df1-a23e-95a202f6bcef"
}
```
packetBody:
```
{
   "limit": 10,
   "offset": 0,
   "entityPurchaseOrder": {
      "orderNo": "order1"
   }
}
```

# UPDATE_PURCHASE_ORDER_INFO
packetHeader:
```
{
   "action": "4004",
   "requestType": "3",
   "sessionId": "60813213-1de4-47c7-a47f-eba5679aff97"
}
```
packetBody:
```
{
   "entityPurchaseOrder": {
      "id": 1,
      "orderNo": "order11",
      "supplierUserId": 4
   },
   "products": [
      {
         "quantity": 110,
         "entityProduct": {
            "id": 1,
            "unitPrice": 510
         }
      },
      {
         "quantity": 160,
         "entityProduct": {
            "id": 2,
            "unitPrice": 610
         }
      }
   ]
}
```