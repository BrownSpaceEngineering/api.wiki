# Radio Current

**URL** : `/equisat/data/radio/radioCurrent`

**Method** : `GET`

Retrieves all radioCurrent objects

## Success Response

**Code** : `200 OK`

**Content example**

```json
[{
  "id": 1,
  "current": 6.2,
  "tid": 1,
  "timestamp": 1
},{
  "id": 2,
  "current": 8.6,
  "tid": 2,
  "timestamp": 2
},{
  "id": 3,
  "current": 10.0,
  "tid": 3,
  "timestamp": 3
},{
  "id": 4,
  "current": 4.3,
  "tid": 4,
  "timestamp": 4
}]
```

***

**URL** : `/equisat/data/radio/radioCurrent/5`

**Method** : `GET`

Retrieve radioCurrent with id 5

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
  "id": 5,
  "current": 10.6,
  "tid": 5,
  "timestamp": 5
}
```

***


