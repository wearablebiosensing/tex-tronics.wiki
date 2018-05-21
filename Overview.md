# Description:

This project aims at evaluating smart textiles that are capable of providing in-home interventions and assessments for Parkinson’s Disease. This treatment plan includes a motor assessment regimen involving movements such as finger tapping, hand flipping, toe-tapping, and foot stomping. The project monitors these aforementioned exercises, via textile sensors, integrated with Bluetooth Low-Energy communication for data recording. These sensors, which are woven into gloves and shoe soles, utilize an Android application capable of connecting to a Home Area Network. Once the exercises are completed, the dataset and subsequent scores are sent to the cloud to be securely stored in our database. The data analysis will provide analytics such as fundamental frequencies (in Hz) and jitter (in %).
***


 
 
# Materials and Methods

## At home kinematic monitoring System-- “Kaya”
 
The lab known as “Wearable Biosensing Lab” has developed an at-home kinematic monitoring system–– “Kaya”, that integrates smart textiles woven into gloves and shoe soles with an Android mobile device for data collection. Kaya consists of four main components: 
1. Textile Sensors 
1. Android App
1. Cloud Server for Analysis, and
1. Data Visualization for Clinicians.
  
 
## Things: Insoles and gloves: 
The things such as insoles and gloves can be classified as constrained devices. Constrained devices can be very small and have very few resources in terms of computing, storage, and so on. They might be able to communicate only through networks that are unable to reach Cloud Platform directly, such as over Bluetooth Low Energy (BLE). The insoles and gloves each have a BLE Nano, one of the smallest Bluetooth 4.1 Low Energy (BLE) development boards in the market. The core is a Nordic nRF51822 (an ARM Cortex-M0 SoC plus BLE capability) running at 16MHz with ultra-low power consumption. The BLE Nano is used to facilitate preprocessing and wireless communication from the textile sensor to a standard edge device, such as the Moto E. The Android device running the companion application utilizes BLE to receive updates from the thing programmable intervals. This update comes in the form of a byte array containing essential information from the thing, including raw sensor data from all enabled sensors. 

## SmartGlove: A companion Android App: 
The things rely on a standard edge device which may resemble small computers. They can route data directly over networks to Cloud Platform. In order for the data from constrained devices to reach Cloud Platform, they need to go through some form of a gateway device. The Edge device used is a Moto E running Android 4.4 with BLE and Wifi hardware. It bridges and maintains the textile sensors to our local fog node using the SmartGlove BLE Application. The Moto E on completion of the exercise sends the data to the local fog over WiFi using the application layer protocol of MQTT.

 
## Cloud server for Analysis:
After the data transferred to the cloud server, we apply various signal processing algorithms to quantify key components in the exercise file. Since the key components such as variable frequencies fast and slow, and tremor-­‐ affected movements, our algorithms provide direct and indirect information about these symptoms in the forms of the duration of the task, speed, and variable signal power components, respectively. The proposed research will help us investigate further on we can tune the algorithms to provide more specific analysis results to Parkinson’s Disease patients and the Clinicians.
 
## Data Visualization for Clinicians:
Currently, our system provides simple graphs depicting the pressure placed on each sensor via line plots. Clinicians are given an access to a web server, where the resulting graphs are stored. Clinicians can track the performance or disease progress of their patients by accessing these graphs. Our current effort is to create an app for clinicians and patients so they also can use their mobile devices (smartphone or tablet PCs) to access their data from anywhere at any time. At the moment, when the data are stored on the patient-­‐side smartphones, they are given unique identifier numbers to protect patients’ privacy and security. In the future, we plan to utilize blockchain managed data storage architecture.