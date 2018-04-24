# LiOn Current

**URL** : `/equisat/data/lion/lionCurrent`

**Method** : `GET`

Retrieves all lionCurrent objects

## Success Response

**Code** : `200 OK`

**Content example**

```json
[{
  "id": 1,
  "index": 2,
  "current": 6.2,
  "tid": 1
},{
  "id": 2,
  "index": 3,
  "curent": 8.6,
  "tid": 2
},{
  "id": 3,
  "index": 4,
  "current": 10.0,
  "tid": 3
},{
  "id": 4,
  "index": 5,
  "current": 4.3,
  "tid": 4
}]
```

***

**URL** : `/equisat/data/lion/lionCurrent/5`

**Method** : `GET`

Retrieve lionCurrent with id 5

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
  "id": 5,
  "index": 3,
  "current": 10.6,
  "tid": 5
}
```

***


