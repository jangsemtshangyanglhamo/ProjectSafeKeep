##**Components used and their functions in the project**
1. Arduino uno (will use xiao esp32 c3 later on): The "brain" of the project. It reads inputs (button presses on the keypad, the slideswitch position), checks if the entered PIN is correct, and controls outputs (moving the servo, lighting the LED, sounding the buzzer). When we switch to the XIAO ESP32-C3, we will gain Wi-Fi/Bluetooth (great for sending alerts or pairing with a camera/app)
2. Breadboard (small): A solderless prototyping board that lets us connect wires and components together cleanly without permanently soldering them—making it easy to swap the Arduino Uno for the XIAO later. 
3. Keypad 4*4: The input device used to type in a passcode/PIN to lock or unlock the system.
4. Micro Servo: The actuator (moving part). It acts as the physical latch or deadbolt, rotating to lock or unlock when the correct PIN is entered.
5. LED: A visual status indicator (e.g., lighting up to show the system is unlocked, locked, or that an error occurred).
6. Resistor (220 ohms): Limits the electric current flowing through the LED so it doesn't burn out.
7. Slidesswitch: A manual toggle input. In this kind of lock project, it is commonly used as a door sensor placeholder (to simulate whether the door is open or closed), an arm/disarm switch, or a manual override/camera trigger in Tinkercad.
8. Piezo: Provides audio feedback—beeping when you press a keypad button, playing a confirmation chime for a correct PIN, or sounding an alarm for wrong attempts.

The code for the circuit was written by chatGPT beacuse I have not learned and I do not know how to use c++.
Ashim Dawa helped me with checking if the circuit works or not and helped me improve what I did wrong and fix the mishaps. 
