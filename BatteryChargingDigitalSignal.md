# BatteryChargingDigitalSignal

**URL** : `/equisat/data/batteryCharging/digitalSignal`

**Method** : `GET`

Retrieves all batteryChargingDigitalSignals

## Success Response

**Code** : `200 OK`

**Content example**

```json
[{
  "id": 1,
  "index": "0",
  "signal": 10.3,
  "timestamp": 12,
  "tid": 1
},{
  "id": 2,
  "index": "1",
  "signal": 11.3,
  "timestamp": 13,
  "tid": 1
},{
  "id": 3,
  "index": "0",
  "signal": 9.6,
  "timestamp": 16,
  "tid": 2
},{
  "id": 4,
  "index": "1",
  "signal": 13.3,
  "timestamp": 17,
  "tid": 2
}]
```

***

**URL** : `/equisat/data/batteryCharging/digitalSignal/5`

**Method** : `GET`

Retrieve batteryChargingDigitalSignal with id 5

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
  "id": 5,
  "index": "1",
  "signal": 12.3,
  "timestamp": 17,
  "tid": 2
}
```

***


