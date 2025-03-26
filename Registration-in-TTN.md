# API-Calls
The Flashertool has the function to create the microcontroller in the TTN. No other Functionalities, such as deleting or changing the sensors, are supported. All API calls can be viewed at the following link: https://www.thethingsindustries.com/docs/api/reference/http/

## Required API Key for Adding Devices to TTN
To add devices to The Things Network (TTN), you need an API key with the appropriate permissions. The API key must have at least the following rights:
* View devices in application - Can be used to see, if a devicename is allready in use
* Create devices in application – Required to register new devices and update existing ones.
You can generate this API key in the TTN Console under Applications → API Keys. Ensure you store it securely, as it grants access to critical application functions.

## KTOR
To send the Requests to the TTN we use KTOR. KTOR is a Kotlin framework for building web servers and making HTTP requests. It is lightweight, asynchronous, and flexible, using Kotlin coroutines for efficiency. You can use it to create APIs or communicate with web services.

💡 Ktor Server → Builds web applications & APIs

💡 Ktor Client → Sends HTTP requests (e.g., fetch data from an API)

## Server-Types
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

***

# Formatting Inputs
The data must be specially formatted so that it arrives correctly in the TTN. The following formatting options are currently required and differ from input to input:
1. Length of the Input
2. Adding 0x
3. Only Digits
4. Random Generation
5. Special Chars (ä, ü, /, %, etc.)

The following input field may contain a maximum of 14 chars. It does not require the addition of “0x”, both numbers and letters may be entered, the name can't be randomly generated, special chars are not permitted (ä, ü, /, etc.).
```kotlin
# This is an example how the End-Device-ID-Field is formated
endDeviceIdField.inputField(
    label = "DeviceID",
    maxLength = 14,
    add0x = false,
    onlyDigits = false,
    randomGeneration = false,
    excluteSpecialChar = true,
    defaultCycle = null
) { newValue ->
    endDeviceId = newValue
}
```


***

# JSON-Request-Bodys
The following is an example JSON request body for the application server. These are required to provide the respective server with the necessary information about the device. File: [JsonRequestBodies.kt](../blob/develop/EcoDrizzleFlasher/composeApp/src/desktopMain/kotlin/org/ecodrizzle/de/JsonRequestBodies.kt)

```json
{
    "end_device": {
        "ids": {
            "device_id": "$deviceID",
            "dev_eui": "$devEUI",
            "join_eui": "$joinEUI",
            "application_ids": {
                "application_id": "$applicationID"
            }
        },
        "version_ids": {
            "brand_id": "heltec",
            "model_id": "wireless-stick-class-a-otaa",
            "hardware_version": "_unknown_hw_version_",
            "firmware_version": "1.0",
            "band_id": "EU_863_870"
        },
        "formatter": {
            "up_formatter": "FORMATTER_APPLICATION"
        }
    },
    "field_mask": {
        "paths": [
            "ids.device_id",
            "ids.dev_eui",
            "ids.join_eui",
            "ids.application_ids.application_id",
            "version_ids.brand_id",
            "version_ids.model_id",
            "version_ids.hardware_version",
            "version_ids.firmware_version",
            "version_ids.band_id",
            "formatters.up_formatter",
            "formatters.down_formatter"
        ]
    }
}
