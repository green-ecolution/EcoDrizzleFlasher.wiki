# API-Calls
The Flashertool has the function to create the microcontroller in the TTN. No other Functionalities, such as deleting or changing the sensors, are supported.

The following servers must be addressed to create a device correctly in the TTN:
1. Application-Server
2. Join-Server
3. Network-Server

### Application-Server
To create the Device on the Application-Server you need the following Requestlink and uses PUT requesttype:
`https://zde.eu1.cloud.thethings.industries/api/v3/as/applications/your-applicationID/devices/your-deviceId`

### Join-Server
To create the Device on the Join-Server you need the following Requestlink and uses PUT requesttype:
`https://zde.eu1.cloud.thethings.industries/api/v3/js/applications/your-applicationID/devices/your-deviceId`

### Networkserver
To create the Device on the Network-Server you need the following Requestlink and uses PUT as requesttype:
`https://zde.eu1.cloud.thethings.industries/api/v3/ns/applications/your-applicationID/devices/your-deviceId`

### Creating the Device to display it in the TTN-UI
In addition to the specific servers, the device must be created with the following link so that it is created and displayed in the TTN within the application: `https://zde.eu1.cloud.thethings.industries/api/v3/applications/your-applicationID/devices`

All API calls can be viewed at the following link: https://www.thethingsindustries.com/docs/api/reference/http/

# JSON-Request-Bodys
