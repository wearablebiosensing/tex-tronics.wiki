# smartGlove: A companion Android App

The things rely on a standard edge device which may resemble small computers. They can route data directly over networks to Cloud Platform. In order for the data from constrained devices to reach Cloud Platform, they need to go through some form of gateway device. The Edge device used is a Moto E running Android 4.4 with BLE and Wifi hardware. It bridges and maintains the textile sensors to our local fog node using the SmartGlove BLE Application.

The mobile application initially scans for available BLE devices. Once BLE devices are discovered the mobile application must filter the discovered devices to consider only Smart Glove hardware and ultimately pair (bond) with the Smart Glove. After the device has paired with the mobile application, data transfer can be initiated over the BLE protocol. After data is acquired the application can then upload said data to a remote server for persistence, redundancy, and future access. The application should also display information to the user and physician. The current mobile application is able to scan for BLE devices, display the available devices along with MAC address, device name, local device name, signal strength, and service ID, connect with the Smart Glove, transfer patient data information, and display the fingers angular information to the user via a dynamic graph.



***

## Employed Application Background

The SmartGlove BLE API was developed for Android mobile devices (smartphones, tablets). If you are not familiar with Android application development, this section will give background on relevant aspects needed in this document. Otherwise, you can skip this section and go straight to SmartGlove Bluetooth Models.
					
Android applications consistst of three basic components: 
* Activities, 
* Services, and 
* Broadcast Receivers. 

Activities are the graphical part of the application which the User interacts with directly. Activities deal with event driven operations such as when a button is clicked or when to display information (for example, to show a picture once is has been downloaded. An activity is the only component that the User will interact with. Services run in the background and are usually designed to complete a single specific task. The most common example to demonstrate the difference between an activity and a service is a music streaming application. The activity will display the song being played and allow the User to pause, play, etc. One possible service in this case would be a service to download the song information (another would be a service to play the audio). The last component, Broadcast Receivers, are meant to allow separate processes, components, or applications to communicate useful information, i.e. battery percentage. Usually, data that is broadcast is not specific to any one application but could be useful to many different applications serving many different purposes. Services and activities can both send and receive broadcasts by implementing or registering a broadcast receiver. Broadcast receivers can also be implemented as a standalone component, however, this is not relevant to the SmartGlove API.
					
In order for all of these different components to interact, some kind of ́’messenger ́’ is needed. In Android, this messenger is called an Intent. A component (described above) will create an Intent and send it to the component it wants to start, stop or communicate with. The Intent can also contain extra information called ́’Extras ́’. These extras can be Strings, ints, floats, or (most importantly in this case) serializable objects. Calling applications interact with the SmartGlove by sending Intents filled with specific information. Luckily, BluetoothLeService provides static methods to take care of packaging the Intents so the Caller does not need to worry about this.

## SmartGlove Bluetooth Models and the Manager

The most fundamental aspect of the SmartGlove BLE API is the BluetoothLeModel. This class is used to represent generic BLE devices. It contains the device address, its current connection state, and a list of its services (represented by BluetoothServiceModels). BluetoothServiceModels contain the service’s UUID as well as a list of all of its characteristics (represented by BluetoothCharacteristicModels). BluetoothCharacteristicModels contains the characteristic’s UUID as well as its current value as a byte[]. By using these models, an abstraction layer is created between the actual BLE device and the API, simplfying the process of communicating with the BLE device.

### BluetoothLeService

The BluetoothLeService is the main service provided by the SmartGlove BLE API. This service provides actions to allow the caller to interact with a BLE device as well as updates to allow the Caller to receive information related to a connected BLE device. Every action that is supported by this service is made available by a static method. The general syntax for an action call is
					
`BluetoothLeService.action(Context, BluetoothLeModel)`
			
where the BluetoothLeModel is retrieved from BluetoothLeModelManager. If the caller is expecting to receive information back from the action requested, it must implement a BleUpdateReceiver, and wait for the appropriate update to be broadcast to the receiver (this is covered in more detail in the next section). Current actions supported by this service are:		

* START - Start the Service and allow it to run in the background.
* STOP - Stop the Service if running. This causes all connected devices to be disconnected.
* CONNECT - Connect to a nearby BLE device.
* DISCONNECT - Disconnect from a connected BLE device.
* DISCOVER SERVICES - Query connected BLE device’s GATT to obtain list of available Services.
* READ CHARACTERISTIC - Get the value of a specific Characteristic (in byte array).
* WRITE CHARACTERISTIC - Set the value of a specific Characteristic.
* NOTIFY - Enable notifications for a specific Characteristic. This allows the service to be automatically updated when the characteristic’s value changes.

### BleUpdateReceiver

The BleUpdateReceiver is a Broadcast Receiver used to transmit ́’Update Packets ́’ to all listening components (activities or services). An update packet consists of the BleUpdate, such as UPDATE CONNECTED, and the BluetoothLeModel which represents the BLE device corresponding to the update. In order for a component to implement the BleUpdateReceiver and begin listening for updates, it must do two things. First, it must create an inner class which extends the BleUpdateReceiver abstract class. This is the receiver which will receive the updates. Usually, a switch statement is used inside the onReceive() method for each possible update. The second thing that must be done is to register this receiver, preferably in the onStart() method, and unregister the receiver, preferably in the onStop() method.

### Interacting with SmartGlove via BluetoothLeService
				
Action packets are sent using Intents this packet is then sent to BluetoothLeService via the following call: `context.startService(intent)`. This packaging is taken care of by the BluetoothLeService itself, allowing the caller to simply call a static method to send an action to the BluetoothLeService. For example, the following snippet sends the START action to BluetoothLeService: BluetoothLeService.START(context).

Update packets are transmitted using Intents, similar to Action packets. When a Ble-UpdateReceiver receives a broadcast, the intent will contain an int representing the BleUpdate and a BluetoothLeModel corresponding to the relevant BLE device. One thing to note is that when a device is connected to, the BluetoothLeModel’s service list is either empty or out of date. In order to interact with the device’s services and characteristics, the caller must first send the DISCOVER SERVICES actions when an already connected BluetoothLeModel. Typically, this is done when the UPDATE CONNECTED update packet is received.
