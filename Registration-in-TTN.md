# API-Calls
The Flashertool has the function to create the microcontroller in the TTN. No other Functionalities, such as deleting or changing the sensors, are supported.

The following servers must be addressed for a device to be created correctly in the TTN:
1. Application-Server
2. Join-Server
3. Network-Server

### Application-Server
To create the Device on the Application-Server you need the following Requestlink:
`https://zde.eu1.cloud.thethings.industries/api/v3/as/applications/your-applicationID/devices/your-deviceId`

### Join-Server
To create the Device on the Join-Server you need the following Requestlink:
`https://zde.eu1.cloud.thethings.industries/api/v3/js/applications/your-applicationID/devices/your-deviceId`

### Networkserver
To create the Device on the Network-Server you need the following Requestlink:
`https://zde.eu1.cloud.thethings.industries/api/v3/ns/applications/your-applicationID/devices/your-deviceId`

All API calls can be viewed at the following link: https://www.thethingsindustries.com/docs/api/reference/http/

# JSON-Request-Bodys
