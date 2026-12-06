Tibber Energy Price Monitoring 

This project provides a script that monitors electricity prices using the Tibber API.

Features

Real-Time Monitoring: Check electricity prices in real-time using the Tibber API.
Configurable Thresholds: Set price thresholds and monitoring intervals.

Requirements

A Daikin Heatpump or similar with smart grid input
A Tibber account and API token.
A Shelly device to run the script.

Access to the device's settings for script configuration.
Setup and Configuration

API Setup: Obtain your API token from the Tibber dashboard and note down the endpoint.

Script Configuration:

Update the the MainScript with your Tibber API details and the threshold values.
Deploy the Script:

Upload the script to your Shelly device.
Ensure the device is connected and can access the Tibber API.
Run the Script:
The script will automatically start monitoring prices and toggle the smart grid relay.
Adjust the thresholds and configurations as needed.
