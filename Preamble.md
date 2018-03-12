# Preamble

**URL** : `/equisat/data/preamble`

**Method** : `GET`

Retrieves all preambles

## Success Response

**Code** : `200 OK`

**Content example**

```json
[{
  "id": 6,
  "callsign": "K1AD",
  "timestamp": 12,
  "message_state": 100,
  "op_state": 101,
  "bytes_in_data": 1,
  "tid": 5
},{
  "id": 7,
  "callsign": "K1AD",
  "timestamp": 12,
  "message_state": 100,
  "op_state": 101,
  "bytes_in_data": 1,
  "tid": 5
},{
  "id": 8,
  "callsign": "K1AD",
  "timestamp": 12,
  "message_state": 100,
  "op_state": 101,
  "bytes_in_data": 1,
  "tid": 5
}]
```

***

**URL** : `/equisat/data/preamble/5`

**Method** : `GET`

Retrieve preamble with id 5

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
  "id": 6,
  "callsign": "K1AD",
  "timestamp": 12,
  "message_state": 100,
  "op_state": 101,
  "bytes_in_data": 1,
  "tid": 5
}
```

***


