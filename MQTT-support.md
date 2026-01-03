The payload is formatted in JSON notation. All measurement data is associated with the measurement ID and user ID from the openScale app.

You can test the openScale sync MQTT support using any MQTT 5 / 3.1 compatible broker, like the public broker from HiveMQ.

> [!NOTE]
> openScale sync uses the MQTT 5 protocol but should also work with MQTT 3.1 protocol.

> [!IMPORTANT]
> The date and time are represented as a formatted string with timezone information (e.g., `2025-12-27T10:30+0100`). Weight is in kilograms (kg), while body fat, muscle mass, and body water are all in percent (%). Conversions to other units must be handled by the respective program.


## Topics & Payloads

### Add a measurement

This is published when a new measurement is saved in openScale.

* Topic: `openScaleSync/measurements/insert`
* Payload:
```JSON
{
  "id": 1,
  "userId": 1,           
  "weight": 80.5,
  "date": "2025-12-27T10:30:00+0100",
  "fat": 22.5,
  "muscle": 35.1,
  "water": 55.8
}
```

### Update a measurement

This is published when an existing measurement is edited.

* Topic: `openScaleSync/measurements/update`
* Payload: (Same format as insert)

```JSON
{
  "id": 1,
  "userId": 1,
  "weight": 81.0,
  "date": "2025-12-27T10:30:00+0100",
  "fat": 22.4
}
```

### Delete a measurement

This is published when a measurement is deleted.

* Topic: `openScaleSync/measurements/delete`
* Payload:

```JSON
{
  "dateTime": "2025-12-27T10:30:00+0100"
}
```

### Clear all measurements

This is published when all measurements for a user are deleted from within openScale.

* Topic: `openScaleSync/measurements/clear`
* Payload: `true`

### Last (latest) measurement

This topic always contains the most recent measurement and is updated after any insert, update, or delete operation. This is useful for dashboards or services like Home Assistant that only need to display the current state. This message is sent with the retain flag set to true.

* Topic: `openScaleSync/measurements/last`
* Payload: (Same format as insert, or an empty payload if no measurements exist)

```JSON
{
  "id":1,
  "userId": 1,
  "weight": 81.0,
  "date": "2025-12-28T11:00:00+0100",
  "fat": 22.3,
  "muscle": 35.2,
  "water": 55.9
}
```

### Full Sync

This is published during a manual full synchronization and sends all measurements one by one.

* Topic: `openScaleSync/measurements/all`
* Payload: (A stream of individual measurement payloads, same format as insert)

## Home Assistant Integration

openScale sync supports MQTT Discovery for Home Assistant. If enabled, the app will automatically publish configuration messages that create and configure sensor entities in Home Assistant for the selected user.

The discovery configuration is published to: `homeassistant/device/openscale/config`

The sensors will listen to the `openScaleSync/measurements/last` topic to get their state updates. The following sensors are created by default:

* Weight
* Body Fat
* Muscle Mass
* Body Water
* Measurement Date

The payload for the Home Assistant discovery topic includes an origin object with the `sw_version` of the openScale sync app.