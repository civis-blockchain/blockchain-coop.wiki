# Coop Rest API

## Query data

Query data in the blockchain

**Method** : `GET`


**URL** : `/`

**Url parameters** :  
  `cmd='query'|'invoke'`  
  `fcn=string`  
  `args=string[]`  


### Success Response

**Code** : `200 OK`


### Sample Call:

```curl
  curl "http://127.0.0.1:9090?cmd=query&fcn=query&args=a"
```


## Invoke data

Invoke transaction in the blockchain

**Method** : `POST`  

**URL** : `/`

### Send json
**Header**
Content-type: application/json

**Body** :  
```
{
    cmd: 'query'|'invoke'
    fcn: string
    args: string[]
}
```

### Send x-www-form-urlencoded
**Header**
Content-type: application/x-www-form-urlencoded

**Body** :  
```
cmd=query|invoke&
fcn=string&
args=string[]
```
#### Success Response

**Code** : `200 OK`

**Response :**
```
{
    "status":"SUCCESS",
    "info":"",
}
```

### Sample Call

```curl
  curl -X POST \
    -H "Content-Type: application/json" \
    -d '{"cmd": "invoke", "fcn": "invoke", "args": ["a", "b", "10"]}' \
    http://127.0.0.1:9090/
```

```curl
  curl -X POST \
    -H "Content-Type: application/x-www-form-urlencoded" \
    -d 'cmd=invoke&fcn=invoke&args=a&args=b&args=10' \
    http://127.0.0.1:9090/
```