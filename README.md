**Smart Foldable Aluminium Axillary Crutch With IoT Integration**

PROBLEM STATEMENT ID: SIH25144
TEAM NAME: INNOVERSESS 
TEAM ID: 83437
THEME: MEDTECH / BIOTECH / HEALTHTECH
CATEGORY: HARDWARE

OUR PROJECT DOES :
1. Supports walking safely : It helps users with mobility issues to walk comfortably using a strong, lightweight, foldable crutch.
2. Monitors weight and balance : The load cell measures the user’s weight on the crutch to ensure proper support and detect overload.
3. Detects falls or unsafe movement : The accelerometer and ultrasonic sensor detect sudden tilts or obstacles to prevent accidents.
4. Sends alerts if needed : Using GSM/GPS modules, it can send location and emergency alerts to caregivers or family in case of a fall.
5. Displays information : The LCD screen shows weight, alerts, and status messages in real time.
6. Foldable and portable : Easy to carry and store due to its foldable design.

PROBLEM STATEMENT : 
Smart Foldable Aluminium Axillary Crutch With IoT Integration For Enhanced Mobility And Rehabilitation.

OUR SOLUTION :
so we came up with a solution which would perfectly align with the ministry of social justice and empowerment's (MoSJE) vision of empowering disadvantages and marginalised groups,including persons with disabilities to lead safe.Which is smart Foldable Aluminium Axillary Crutch with IoT integration, sensor fusion and intelligent motor control, with a lower-limb exoskeleton that enhances mobility and rehabilitation with the data's received from the crutch. It continuously monitors load, balance, posture, and gait of the user providing real-time alerts to detect fall and overload injuries while ensuring safer and faster recovery and thses data is also transfered to the analytical platform to progress tracking by caretakers and physiotherapists. The unifold system of the crutch  helps in stability and reduces the risk of multi fold locking system . the built in sensor of the ultrasonic sensor detects obstacle and object in the range of 30cm, which would be help the blind community .The LED and reflective tape improves the night time vision. Altogether, the solution promotes safe, dignified, and productive living for persons with mobility challenges.

FEATURES :
•	Foldable Design :  Easily collapsible for portability and storage.
•	Lightweight Aluminum Body :  Strong yet light for easier use.
•	Shock Absorption :  Reduces stress on hands and arms during walking.
•	Load Detection :  Uses a load cell sensor to measure weight/pressure for user safety.
•	Fall Detection & Alert :  Uses accelerometer/gyroscope to detect falls and send alerts via GSM/GPS.
•	Pre-Fall Detection :  Can sense imbalance before a fall occurs and alert the user.
•	Bluetooth Connectivity :  Can connect to a smartphone app to monitor usage, fall alerts, and health data.
•	Battery Powered :  Rechargeable battery to power sensors and GSM module.
•	User-Friendly Display : LCD or small display to show weight, battery, and alerts.
•	Low Maintenance & Durable : Corrosion-resistant and long-lasting materials.

 TECHNOLOGIES USED :
1. Embedded Systems Technology
•	ESP32 / Arduino microcontroller
•	Real-time data processing
•	Sensor integration
•	Interrupt-based input handling
2. IoT (Internet of Things) Technology
•	WiFi communication (ESP32 → server communication)
•	Wireless data transmission between sender & receiver
•	Remote monitoring capability
3. Wireless Communication Technology
•	GSM (SIM900/SIM800) for SMS alerts
•	GPS (NEO-6M) for live location tracking
•	WiFi networking (AP mode + client mode)
4. Sensor Technology
•	ADXL345 accelerometer (fall detection)
•	HX711 + Load Cell (weight/load measurement)
•	Ultrasound sensor (optional obstacle detection)
•	Accelerometer/Gyro-based movement sensing
5. Motor Control Technology
•	DC motor
•	Motor driver
•	Angle control & speed control
•	Automated adjustment (auto mode)
6. Human–Machine Interface (HMI)
•	16×2 I2C LCD display
•	Keypad input (manual mode selection)
•	Buzzer alerts
•	Buttons (forward, backward)
7. Software Technologies
•	Arduino IDE
•	C/C++ programming
•	Embedded C coding
•	Serial communication
Data formatting & packet transmission
8. Navigation Technology
•	GPS positioning (latitude, longitude)
•	Real-time location mapping
•	Emergency location SMS
9. Safety Technology
•	Pre-fall detection (accelerometer threshold)
•	Auto alert system
•	Motor locking for safety
•	Weight threshold safety logic
10. Mechanical/Mechatronics Technology
•	Foldable crutch mechanism
•	Structural design
•	Motor-based height/angle adjustment
•	Load-bearing mechanical design

COMPONENTS :
1. HX711 Load Cell & Strain Gauge : Used for real-time load and balance monitoring to detect overload and ensure safe weight distribution. Provides high-precision measurements even with small weight changes.
2. ADXL345 Accelerometer : Enables fall prediction and posture stability analysis through precise motion sensing. Helps identify abnormal movement patterns during rehabilitation.
3. HC-SR04 Ultrasonic Sensor : Provides obstacle detection and safe-distance alerts to prevent user collisions. Offers fast response time for real-time obstacle avoidance.
4. NEO-6M GPS Module : Tracks user location in real time for safety monitoring and emergency support. Maintains stable satellite lock even in semi-obstructed areas. 
5. SIM900A GSM Module : Sends instant caretaker alerts during emergencies or instability events. Supports global GSM frequencies for reliable communication.
6. L298N Motor Driver & DC Motor : Powers the motor-assisted foldable hinge mechanism for smooth portability. Allows bi-directional motor control for smooth folding and unfolding.
7. Exoskeleton Actuators & Motion Sensors : Assist ankle calf movement, correct gait, and support lower-limb rehabilitation. Prevents muscle overuse by limiting excessive torque.
8. IoT Dashboard System (ESP8266/Cloud Integration) : Displays live load graphs, instability alerts, gait analytics, and caretaker notifications. Allows remote monitoring so physiotherapists can track patient progress anytime.

WORKING FLOW : 
	Sensors installed on the crutch and exoskeleton continuously collect data such as load, motion, distance, posture, and user location.
	The ESP8266 processes this sensor data and transmits it securely to the cloud server in real time.
	The IoT dashboard analyzes and visualizes the user’s gait, balance, overload patterns, and rehabilitation progress.
	The motorized mechanism automatically folds or unfolds the crutch based on user action or control input.
	If instability, excessive load, or abnormal movement is detected, the system instantly sends alerts to the caretaker for quick response.

STEPS TO INSTALL AND RUN THE PROJECT:
1. Set up hardware :
•	Assemble all components: Arduino, sensors (ultrasonic, load cell, accelerometer), motor, GSM/GPS modules, LCD display, battery, etc.
•	Connect components according to the circuit diagram.
2. Install required software : 
•	Install Arduino IDE on your computer.
•	Install any required libraries for sensors and modules (e.g., HX711, Adafruit_ADXL345, LiquidCrystal_PCF8574).
3. Connect Arduino to PC :
•	Use a USB cable to connect Arduino board to your computer.
•	Select the correct board type and COM port in Arduino IDE.
4. Upload the code : 
•	Open your project code in Arduino IDE.
•	Verify (compile) the code to check for errors.
•	Upload the code to the Arduino.
5. Power the system :
•	Switch on the battery/power supply.
•	Make sure all modules and sensors are powered correctly.
6. Test the sensors and modules : 
•	Check if LCD displays readings.
•	Test load cell, accelerometer, and ultrasonic sensor outputs.
•	Ensure GSM/GPS modules are working and sending data if used.
7. Run the project
•	Perform the actions the crutch is supposed to do (e.g., weight detection, fall alert, display status).
•	Monitor outputs and check if everything is functioning as expected.
8. Troubleshoot if needed :
•	If sensors or modules don’t respond, check connections, code, and power supply.
•	Adjust thresholds in code if needed (e.g., load cell sensitivity).

REFERENCES : 
https://www.mdpi.com/1424-8220/23/8/4151
https://www.mdpi.com/2227-7080/13/8/346
https://www.mdpi.com/1424-8220/20/15/4329
https://depwd.gov.in/







