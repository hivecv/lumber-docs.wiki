# Functionalities

In this section, we will be discussing the core functionalities that LumberHub and LumberSDK will offer to their users. 

We have divided these functionalities into three main categories - data aggregation, device configuration, and developer-facing features. The data aggregation category includes methods for uploading various forms of data such as RGB frames, depth frames, GPS positions, and more. The device configuration category includes the ability for developers to define a configuration schema for the hub and for users to input the correct data. The developer-facing features include live preview, shell access, and logging capabilities, which are only accessible if the developer enables them through specific methods in the SDK.

## Data Aggregation

Gather and organize different types of data in a centralized location, accessible through either a REST API or WebSockets.

Tracked in https://github.com/hivecv/lumber-sdk/issues/1

## Device Configuration

Allow users to set and verify the settings of their devices through the SDK in an easy and efficient manner.

Tracked in https://github.com/hivecv/lumber-sdk/issues/2

## Developer-facing features

This section focuses on the specific functionalities within the LumberSDK that are aimed at simplifying the integration and management of devices for app creators.

### Live Preview

Stream live video to users through either WebRTC or MJPEG for real-time monitoring.

### Shell Access

Provide users with remote access to the device's shell through either WebRTC or a socket connection.

### Logging

Track and record system activities, making log files easily accessible through the hub.
