# Processor Temperature

**URL** : `/equisat/data/processorTemperature/processorTemperature`

**Method** : `GET`

Retrieves all processorTemperature objects

## Success Response

**Code** : `200 OK`

**Content example**

```json
[{
  "id": 1,
  "temperature": 6.2,
  "tid": 1,
  "timestamp": 1
},{
  "id": 2,
  "temperature": 8.6,
  "tid": 2,
  "timestamp": 2
},{
  "id": 3,
  "temperature": 10.0,
  "tid": 3,
  "timestamp": 3
},{
  "id": 4,
  "temperature": 4.3,
  "tid": 4,
  "timestamp": 4
}]
```

***

**URL** : `/equisat/data/processorTemperature/processorTemperature/5`

**Method** : `GET`

Retrieve processorTemperature with id 5

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
  "id": 5,
  "temperature": 10.6,
  "tid": 5,
  "timestamp": 5
}
```

***


