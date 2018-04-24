# Imu Magnetometer

**URL** : `/equisat/data/imu/imuMagnetometer`

**Method** : `GET`

Retrieves all imuMagnetometer objects

## Success Response

**Code** : `200 OK`

**Content example**

```json
[{
  "id": 1,
  "x": 2,
  "y": 6,
  "z": 4,
  "tid": 1,
  "timestamp": 1
},{
  "id": 2,
  "x": "4",
  "y": 19,
  "z": 40,
  "tid": 2,
  "timestamp": 2
},{
  "id": 3,
  "x": "5",
  "y": 11,
  "z": 4,
  "tid": 3,
  "timestamp": 3
},{
  "id": 4,
  "x": "7",
  "y": 2,
  "z": 5,
  "tid": 4,
  "timestamp": 4
}]
```

***

**URL** : `/equisat/data/imu/imuMagnetometer/5`

**Method** : `GET`

Retrieve imuMagnetometer with id 5

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
  "id": 5,
  "x": "7",
  "y": 10,
  "z": 11,
  "tid": 4,
  "timestamp": 5
}
```

***


