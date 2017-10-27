//set sessionId taken from response of SIGN_IN

# ADD_SUPPLIER_INFO
packetHeader
```
{
  "action": "3003",
  "requestType": "3",
  "sessionId": "5da3753c-70b8-44f3-9ac8-417b8f333ed5"
}
```

packetBody:
```
{
  "entitySupplier": {
    "userId": 0
  },
  "entityUser": {
    "firstName": "Supplier",
    "lastName": "3",
    "email": "supplier3@gmail.com",
    "password": "pass"
  }
}
```

# UPDATE_SUPPLIER_INFO
packetHeader:
```
{
  "action": "4003",
  "requestType": "3",
  "sessionId": "5da3753c-70b8-44f3-9ac8-417b8f333ed5"
}
```
packetBody:
```
{
  "entitySupplier": {
    "id": 1,
    "userId": 3
  },
  "entityUser": {
    "firstName": "Supplier",
    "lastName": "11",
    "id": 3,
    "email": "supplier11@gmail.com",
    "password": "pass"
  }
}
```

# FETCH_SUPPLIER_INFO
packetHeader:
```
{
  "action": "2009",
  "requestType": "2",
  "sessionId": "d292d914-08dc-4fea-b7eb-8ea1b61811d2"
}
```
packetBody:
```
{
  "entitySupplier": {
    "id": 1
  }
}
```

# FETCH_SUPPLIERS
packetHeader:
```
{
  "action": "2010",
  "requestType": "2",
  "sessionId": "a6f4f896-31c4-4976-bae4-6e3eb8a8775a"
}
```
packetBody:
```
{
  "limit": 10,
  "offset": 0,
  "entityUser": {
    "firstName": "a"
  }
}
```