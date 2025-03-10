# Main Components of the UI
The user interface contains five input fields and one button. The important data required by the TTN to create the microcontroller can be entered in the input fields.
1. DeviceID
2. JoinEUI
3. DevEUI
4. AppKey
5. Sensor-Description
6. Button for registering the microcontroller in the TTN and for flashing the code to the ESP32

### DeviceID
The DeviceID is a unique name for the device in the TTN.

### JoinEUI
The JoinEUI is a unique identifier for a LoRaWAN application (64-bit / 8-byte). It helps to assign a device to a specific application during the OTAA (Over the air activation) join process.

### DevEUI
The DevEUI is a globally unique device identifier (64-bit / 8-byte). It identifies an individual LoRaWAN device and is normally specified by the manufacturer.

### AppKey
The AppKey is a 128-bit key (16 bytes) that is only known to the device and the network server. It is required for OTAA to ensure secure encryption of communication. The AppKey is used together with the DevEUI and JoinEUI to derive the session keys (NwkSKey and AppSKey) for the actual LoRaWAN communication.

### Sensor-Description
The sensor description is optional. Additional information can be saved here if necessary.

### Register-/Flash-Button
The button is disabled until all data has been entered in the fields. The button triggers two different actions, which are executed one after the other. This sequence must be maintained, otherwise the sensor cannot be properly registered in the TTN and will not work.

1. Register sensor in TTN

The first step is to register the sensor in the TTN. The data previously entered by the user is used for this. This process takes little time and if an error occurs, the sensor is not registered.

2. Flashing the microcontroller

In this step, the microcontroller is flashed with the necessary software. First, the latest version is automatically downloaded from GitHub. The code is then flashed to the ESP32. This takes some time. If an error occurs, the ESP32 is not flashed.