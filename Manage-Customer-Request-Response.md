//set sessionId taken from response of SIGN_IN

# ADD_CUSTOMER_INFO
packetHeader:
```
{
   "action": "3002",
   "requestType": "3",
   "sessionId": "5da3753c-70b8-44f3-9ac8-417b8f333ed5"
}
```

packetBody:
```
{
   "entityCustomer": {
      "userId": 0
   },
   "entityUser": {
      "firstName": "Customer",
      "lastName": "3",
      "email": "customer3@gmail.com",
      "password": "pass"
   }
}
```

# UPDATE_CUSTOMER_INFO
packetHeader:
```
{
   "action": "4002",
   "requestType": "3",
   "sessionId": "5da3753c-70b8-44f3-9ac8-417b8f333ed5"
}
```
packetBody:
```
{
   "entityCustomer": {
      "id": 1,
      "userId": 5
   },
   "entityUser": {
      "firstName": "Customer",
      "lastName": "11",
      "id": 5,
      "email": "customer11@gmail.com",
      "password": "pass"
   }
}
```

# FETCH_CUSTOMER_INFO
packetHeader:
```
{
   "action": "2007",
   "requestType": "2",
   "sessionId": "5da3753c-70b8-44f3-9ac8-417b8f333ed5"
}
```
packetBody:
```
{
   "entityCustomer": {
      "id": 1
   }
}
```

# FETCH_CUSTOMERS
packetHeader:
```
{
   "action": "2008",
   "requestType": "2",
   "sessionId": "5da3753c-70b8-44f3-9ac8-417b8f333ed5"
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