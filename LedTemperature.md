# LED Temperature

**URL** : `/equisat/data/led/ledTemperature`

**Method** : `GET`

Retrieves all ledTemperature objects

## Success Response

**Code** : `200 OK`

**Content example**

```json
[{
  "id": 1,
  "index": 2,
  "temperature": 6.2,
  "timestamp": 1,
  "tid": 1
},{
  "id": 2,
  "index": 3,
  "temperature": 8.6,
  "timestamp": 2,
  "tid": 2
},{
  "id": 3,
  "index": 4,
  "temperature": 10.0,
  "timestamp": 3,
  "tid": 3
},{
  "id": 4,
  "index": 5,
  "temperature": 4.3,
  "timestamp": 4,
  "tid": 4
}]
```

***

**URL** : `/equisat/data/led/ledTemperature/5`

**Method** : `GET`

Retrieve ledTemperature with id 5

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
  "id": 5,
  "index": 3,
  "temperature": 10.6,
  "timestamp": 5,
  "tid": 4
}
```

***


