#MAX/MSP-BASED NGIMU FEATURE EXTRACTOR

This Max/MSP-based feature extractor allows you to use an NGIMU motion sensor as an input device for Wekinator. It receives sensor data via OSC and converts it into a selection of features that can be sent to Wekinator for machine learning and interactive applications.
The feature extractor can provide the following inputs:
• Euler angles (X, Y, Z),
• Quaternion values (X, Y, Z),
• Normalized accelerometer values,
• Movement energy calculated (using RMS),
• Movement trigger, generated when the energy exceeds a user-defined threshold,
• Movement density, calculated using a custom algorithm based on the time between successive movements,
• Button state,
• Battery level.
The user can select which features should be sent to Wekinator, allowing the system to be adapted to different applications and reducing the number of unnecessary inputs.

#Requirements
• NGIMU motion sensor,
• Computer running macOS or Windows,
• Both devices connected to the same Wi-Fi,
• Max/MSP.
No additional external libraries or software are required.
Max/MSP is required to run the feature extractor. A free Max runtime can be used if you only need to run the patch; a full Max license is required if you want to edit the Max patcher.

#Setup
The NGIMU sensor and the computer running the feature extractor must be connected to the same Wi-Fi network. Configure the NGIMU to send its OSC data to the IP address of the computer running the feature extractor and to the appropriate OSC port. In the feature extractor, enter the IP address and port used for communication with the NGIMU. The feature extractor receives the sensor data and processes it in real time.
Using the feature extractor with Wekinator
1 Open both the feature extractor in Max/MSP (mjm.NGIMU.basic) and OSC send to Wekinator (mjm.NGIMU.sendWEK).
2 Make sure that the NGIMU is connected and sending OSC data to the computer.
3 Select which sensor features you want to use as Wekinator inputs (ROUTER).
4 Open Wekinator and create a new project.
5 Set the number of inputs in Wekinator to correspond to the number of selected features.
6 Wekinator receives the feature data using OSC on its default port 6448 and the default message:?/wek/inputs
7 Train a classifier or regression model in Wekinator using the incoming sensor data.The feature extractor can therefore be used both for classification and regression projects. For example, different gestures or movement patterns can be used as classes, while continuous sensor values such as movement energy, orientation, or movement density can be used to control continuous parameters.

Configuration
The feature extractor provides several parameters that can be adjusted without modifying the Max patcher:
• Select which features are sent to Wekinator.
• Calibrate the minimum and maximum values used for the movement energy.
• Adjust the parameters used to calculate movement energy.
• Adjust the parameters used to calculate movement density.
• Set the threshold used to detect movement triggers.
• Configure the movement gate used for detecting individual gestures or movements.
• Enable or disable the visual display of incoming and calculated parameters.
The visual parameter display can be disabled when it is not needed. This can reduce the computational load on the computer and is useful when the system is being used in a performance situation.

#Technical information – summary
Communication between the NGIMU and the feature extractor uses OSC protocol. Communication between the feature extractor and Wekinator also uses OSC. Wekinator receives the processed features on its default OSC port 6448 using the message: /wek/inputs.
The feature extractor processes the incoming sensor data in real time and calculates additional features such as movement energy, movement triggers, and movement density BEFORE sending the selected values to Wekinator.
