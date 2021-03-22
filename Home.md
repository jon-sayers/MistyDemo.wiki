[HOME](https://github.com/jon-sayers/MistyDemo/wiki/)

# Embedded Air Quality Monitor

Welcome to my solution for the Software IoT Engineer Coding Challenge. This was a great little project and I really enjoyed it. I got the opportunity to implement some of the ideas I’ve been working on for Linux based IoT devices and also implemented ‘Digital Twin’ functionality from Azure IoT Hub for the first time.

Not much to see as far as screenshots, as both the cloud and device modules do most there work in the console, but I’m looking forward to demonstrating the functionality and running through the code.

Thanks again for the opportunity, Jon.

## The Business Case

An IoT device that measures air quality is obviously very useful, and the data saved to the cloud would be valuable. An obvious addition would be to include a BME280 sensor, which measures Barometric Pressure, Relative Humidity and Temperature. This would give us more data points and help to predict when air quality might be bad.

To progress this proof of concept towards an MVP we would need to address standard IoT device features, such as initial network connection, cloud onboarding and issues around operating system security.

An enclosure for the device would also need to be designed and prototyped.


### Microcontroller based solution?

If the final scope of this project goes no further than the functionality outline in the brief, then the first question that comes to mind is: Why use a Linux bases Single Board Computer? Many Microcontrollers can handle this functionality from a simple C++ sketch thus eliminating many of the issues involved in securing an entire operating system for commercial distribution. Smaller form factor, lower energy, faster reboot, cheaper… there would be lots of reasons to consider this approach.

##

[![Architecture Sketch](https://sayers.cloud/images/default/400/architecture01.png)](https://github.com/jon-sayers/MistyDemo/wiki/Architecture-Sketch)  [![Provisioning Sketch](https://sayers.cloud/images/default/400/provisioning01.png)](https://github.com/jon-sayers/MistyDemo/wiki/Provisioning-Sketch) 

## Implementation: Cloud Environment

As you can see from my sketches above, I chose to implement the solution in Azure. I’ve been using Azure for years and I am familiar with most of the offerings. I implemented Stage 1 above on a live IoT Hub, but the Azure Function is running in Emulator on my local machine during testing.

The function has an output value for Cosmos Database, which isn’t strictly ‘cold storage’ but it enables me to test the system and could easily be swapped out to other solutions such as an Azure Storage Account. I altered the standard .Net Core Function structure to include a Startup class. This enables us to inject functionality into the function so going forward we can easily expand the features, for example, we could add an HTTP Client that verified the incoming message hash against the devices account details.

The function triggers an IoT Hub Function that sends data to the device. This is currently simulated using the number of received messages as a trigger. A list of the last 100 received messages is stored in a local object and is an example of how you could decide to trigger the warning. Alternatively, a call to the Cosmos Database could be used.

The Device Twin in the IoT Hub has been amended to include Frequency and Alerts, these are passed to the device whenever saved in the portal or programmatically. Rather than just parsing a threshold for the sensor readings, I have included basic rules to evaluate. This enables far more flexibility when controlling the device from the twin.

This proof of concept shows the basic required functionality and offers a framework to expand this further. The Stage 2 deployment sketched out above is one example of how the system could be expanded to offer far greater insight.

The onboarding sketch above shows the basic process for onboarding the device, both into the application and the cloud environment. The first three steps using the Web App enable us to collect and set secrets and salts to ensure we can authenticate the source and content of all messages going forward. It would be worth considering a Cryptographic Co-Processor such as the ATECC608 to provide a truly unique ID and cryptographic functionality.

For now, I've implemented the Cosmos DB functionality into an existing project, so we can view the results in a WebApp I previously developed.

##

![.Net Core Embedded App](https://sayers.cloud/images/default/300/kioskapppt1.png)

## Implementation: Simple Simulated device

If you could now please forget my earlier case for using Microcontrollers and a simple C++ sketch, as I implement a full .Net Core Multi-threaded application on Linux to solve this problem!

The diagram above shows an application design I have been working on to run .Net Core apps on a Raspberry Pi. Including an HTML Kiosk running on a connected screen. I’m currently writing about this [here](https://sayers.cloud/ramblings/net_core_pi) (under construction). For this proof of concept, I will use this pattern, but we are concentrating on the CLOUD, SERIAL and BROKER components. However, the remaining components illustrate how we could easily expand upon this to create a more capable application.

.Net Core is a powerful and robust option for IoT Edge Development, as well as running natively on Linux it can be containerised. Azure IoT Edge would be another option for this solution and may become suitable if more functionality is required, currently, I would say it would be overkill.
The ConcurrentQueue of Readings in the MQueue class, which is available to both the Hosted Services (MSensorService and MHubService), means the reading and sending can run independently, mitigating any temporary lack of internet connection.

My favourite feature is the ability to control alerts by evaluating parameterized SQL statements sent as rules from the device twin. This functionality could be expanded to include additional environmental variables such as Date and Time.

There really is a barebones proof of concept, that with some normalisation could become a good starting point for any Linux based IoT Sensor. 

I've really enjoyed this challenge, thanks, Jon
