# Workflow to flash a Microcontroller
This guide explains how to use the software to set up your controller for The Things Network (TTN). The software automates the registration of the controller in the TTN and then flashes it with the required firmware.

## 1. Login
To access the software, you need to log in via Keycloak. When starting the application, you will be redirected to the Keycloak login page.

1. Enter your username and password.
2. If multi-factor authentication (MFA) is enabled, follow the on-screen instructions to complete the process.
3. After successful login, you will be get e message in the Browser, that you are succesfully loged in. Then you can go back to the Software and you can proceed to enter your credentials for TTN integration.

## 2. Enter Credentials
After logging in, you need to enter the required credentials for device registration. These details are necessary to set up the controller in The Things Network (TTN).

Required Fields:
* Device ID – A unique identifier for the device in TTN.
* JoinEUI – The Join Server identifier, required for OTAA activation. (Can be generated automatically)
* DevEUI – The unique device identifier. (Can be generated automatically)
* AppKey – The key used for secure communication. (Can be generated automatically)
* Send Interval – Defines how often the device transmits data.
* Sensor Description – A short description of the connected sensors.

You can manually enter the values or use the "Generate" button to automatically create JoinEUI, DevEUI, and AppKey. Once all fields are filled in, proceed to the next step to register the device in TTN by clicking tne "Sensor Flashen"-Button.

## 3. Registration in TTN
Once the credentials are entered, the software automatically registers the controller in The Things Network (TTN). This process ensures the device is properly linked to the TTN application.

Registration Process:
1. The software sends the provided Device ID, JoinEUI, DevEUI, and AppKey to TTN.
2. TTN processes the request and adds the device to the application.
3. If the registration is successful, a confirmation message is displayed. (✅ Sensor has been successfully registered in TTN)

Error Handling:
If an error occurs during registration, the software displays an error message. (❌ Failed to register the sensor in TTN)

The user can correct the input and retry the registration.

Once the device is successfully registered, proceed to flashing the microcontroller.

## 4. Flashing the Microcontroller
After the device is successfully registered in The Things Network (TTN), the next step is to flash the microcontroller with the latest firmware. This ensures that the controller is running the most up-to-date software for proper operation.

### Flashing Process:
#### 1. Prepare for Flashing
Ensure the microcontroller is connected via USB. The correct port and board type are detected automatically.

#### 2. Downloading the Latest Firmware
The software automatically pulls the latest firmware from the GitHub repository. This ensures that the newest features and bug fixes are included.

#### 3. Uploading Firmware using Arduino CLI
The software uses the Arduino CLI to compile and upload the firmware to the microcontroller. The process starts automatically and may take a few moments. (About 1,5 Minutes)

#### 4. Confirmation and Error Handling
If the flashing is successful, a confirmation message is displayed. (✅ Flashing completed successfully!)

If an error occurs (board isn't connected, e.g.), an error message will be displayed. (❌ Flashing failed)

#### :white_check_mark: Once the registration and flashing is complete, the microcontroller is ready for use with TTN.

***

P.S. Please note that the error messages mentioned above are currently in German within the code.