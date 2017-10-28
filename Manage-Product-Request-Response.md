//set sessionId taken from response of SIGN_IN

# FETCH_ALL_PRODUCT_CATEGORIES
packetHeader:
```
{
   "action": "2002",
   "requestType": "2",
   "sessionId": "934b4a30-d409-4b98-84c7-ec209ba8fbd6"
}
```
packetBody:
```
{}
```

# FETCH_ALL_PRODUCT_TYPES
packetHeader:
```
{
   "action": "2003",
   "requestType": "2",
   "sessionId": "934b4a30-d409-4b98-84c7-ec209ba8fbd6"
}
```
packetBody:
```
{}
```

# FETCH_ALL_UOMS
packetHeader:
```
{
   "action": "2004",
   "requestType": "2",
   "sessionId": "934b4a30-d409-4b98-84c7-ec209ba8fbd6"
}
```
packetBody:
```
{}
```

# ADD_PRODUCT_INFO
packetHeader:
```
{
   "action": "3001",
   "requestType": "3",
   "sessionId": "7a5b0eaf-e38d-44f1-b84f-d5f20507d566"
}
```
packetBody:
```
{
   "name": "product1",
   "code": "code1",
   "categoryId": 1,
   "categoryTitle": "Product category1",
   "typeId": 1,
   "typeTitle": "Product type1"
}
```

# UPDATE_PRODUCT_INFO
packetHeader:
```
{
   "action": "4001",
   "requestType": "3",
   "sessionId": "7a5b0eaf-e38d-44f1-b84f-d5f20507d566"
}
```
packetBody:
```
{
   "id": 1,
   "name": "product11",
   "code": "code11",
   "categoryId": 1,
   "categoryTitle": "Product category1",
   "typeId": 1,
   "typeTitle": "Product type1"
}
```

# FETCH_PRODUCT_INFO
packetHeader:
```
{
   "action": "2005",
   "requestType": "2",
   "sessionId": "934b4a30-d409-4b98-84c7-ec209ba8fbd6"
}
```
packetBody:
```
{
   "id": 1
}
```

# FETCH_PRODUCTS
packetHeader:
```
{
   "action": "2006",
   "requestType": "2",
   "sessionId": "9c44bf8b-5397-4ead-86a0-8696b23a19f9"
}
```
packetBody:
```
{
   "limit": 10,
   "offset": 0,
   "entityProduct": {
      "name": "product1",
      "code": "code1"
   }
}
```