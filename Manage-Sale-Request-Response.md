//set sessionId taken from response of SIGN_IN

# ADD_SALE_ORDER_INFO
packetHeader:
```
{
   "action": "3005",
   "requestType": "3",
   "sessionId": "60813213-1de4-47c7-a47f-eba5679aff97"
}
```
packetBody:
```
{
   "entitySaleOrder": {
      "orderNo": "order1",
      "customerUserId": 5
   },
   "products": [
      {
         "quantity": 10,
         "entityProduct": {
            "id": 1,
            "unitPrice": 700
         }
      },
      {
         "quantity": 20,
         "entityProduct": {
            "id": 2,
            "unitPrice": 800
         }
      }
   ]
}
```

# FETCH_SALE_ORDER
packetHeader:
```
{
   "action": "2013",
   "requestType": "2",
   "sessionId": "e8c4c4d3-7994-4d8e-bd56-f6ed5553cfd1"
}
```
packetBody:
```
{
   "entitySaleOrder": {
      "orderNo": "order1"
   }
}
```

# FETCH_SALE_ORDERS
packetHeader:
```
{
   "action": "2014",
   "requestType": "2",
   "sessionId": "cfc01815-d997-4df1-a23e-95a202f6bcef"
}
```
packetBody:
```
{
   "limit": 10,
   "offset": 0,
   "entitySaleOrder": {
      "orderNo": "order1"
   }
}
```

# UPDATE_SALE_ORDER_INFO
packetHeader:
```
{
   "action": "4005",
   "requestType": "3",
   "sessionId": "60813213-1de4-47c7-a47f-eba5679aff97"
}
```
packetBody:
```
{
   "entitySaleOrder": {
      "id": 1,
      "orderNo": "order1",
      "customerUserId": 5
   },
   "products": [
      {
         "quantity": 11,
         "entityProduct": {
            "id": 1,
            "unitPrice": 710
         }
      },
      {
         "quantity": 21,
         "entityProduct": {
            "id": 2,
            "unitPrice": 810
         }
      }
   ]
}
```