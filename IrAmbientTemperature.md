# IR Ambient Temperature

**URL** : `/equisat/data/irSensor/irAmbientTemperature`

**Method** : `GET`

Retrieves all irAmbientTemperature objects

## Success Response

**Code** : `200 OK`

**Content example**

```json
[{
  "id": 1,
  "index": 2,
  "temperature": 6.2,
  "tid": 1,
  "timestamp": 1
},{
  "id": 2,
  "index": 3,
  "temperature": 8.6,
  "tid": 2,
  "timestamp": 2
},{
  "id": 3,
  "index": 4,
  "temperature": 10.0,
  "tid": 3,
  "timestamp": 3
},{
  "id": 4,
  "index": 5,
  "temperature": 4.3,
  "tid": 4,
  "timestamp": 4
}]
```

***

**URL** : `/equisat/data/irSensor/irAmbientTemperature/5`

**Method** : `GET`

Retrieve irAmbientTemperature with id 5

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
  "id": 5,
  "index": 3,
  "temperature": 10.6,
  "tid": 4,
  "timestamp": 5
}
```

***


