# SIGN_IN
packetHeader:
```
{
   "action": "1001",
   "requestType": "1",
   "sessionId": "sessionId-111"
}
```

packetBody:
```
{
   "userName": "admin@gmail.com",
   "password": "pass"
}

```
//set sessionId taken from response of SIGN_IN

# FETCH_USER_INFO
packetHeader:
```
{
   "action": "2001",
   "requestType": "2",
   "sessionId": "fb54dbfd-46dc-4ca4-9ab4-cba8d40363f0"
}
```

packetBody:
```
{
}
```

# SIGN_OUT
packetHeader:
```
{
   "action": "1002",
   "requestType": "1",
   "sessionId": "24db3bb4-5122-4d97-abd9-fb15bd8a5b75"
}
```

packetBody:
```
{
}
```
