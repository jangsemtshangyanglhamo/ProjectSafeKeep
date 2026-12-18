##**Circuit**
Phase 1: Build the Circuit in Tinkercad.

1.Create a New Tinkercad Circuit Project
  Log in to Tinkercad, click Circuits in the left sidebar, and select + New Circuit. Rename your project at the top-left to 
  "Camera-Integrated Locking System" so it is ready for your design file submission.

2.Place All Components on the Workspace:
  Set the component dropdown on the right from Basic to All, then search for and drag the following items onto the canvas: 1x Arduino Uno R3,
  1x Breadboard Small, 1x Keypad 4x4, 1x Micro Servo, 1x Slideswitch, 1x Piezo, 1x LED, and 1x Resistor (click the resistor and set its value
  to 220 Ω). (Without a resistor, an LED takes in too much electricity from the Arduino's 5V pin and instantly burns out.To find the right 
  resistor size, we do this simple math:
  $$\frac{5\text{V (Arduino)} - 2\text{V (LED)}}{0.015\text{A (safe current)}} = 200\ \Omega$$Since 200 Ω resistors aren't commonly made,
  we use the next closest standard size: 220 Ω. It keeps the LED bright, safe, and lasts long.

3.Set Up Shared Power and Ground Rails:
  Connect a red wire from the Arduino 5V pin to the positive (+) rail on the breadboard. Connect a black wire from the Arduino GND pin to 
  the negative (-) rail on the breadboard.

4.Wire the 4x4 Matrix Keypad:
  Looking at the 8 pins along the bottom of the 4x4 Keypad from left to right, connect the first four row pins (Row 1, Row 2, Row 3, Row 4) 
  directly to Arduino digital pins 9, 8, 7, and 6. Connect the remaining four column pins (Col 1, Col 2, Col 3, Col 4) directly to Arduino 
  digital pins 5, 4, 3, and 2.

5.Wire the Micro Servo Lock Bolt:
  Hover over the three wires on the Micro Servo to check their labels. Connect Power (red) to the breadboard + rail, Ground (brown/black) 
  to the breadboard - rail, and Signal (orange) to Arduino digital pin 10.

6.Wire the Door Sensor, Camera LED, and Buzzer:
  6.Wire the Door Sensor, Camera LED, and Buzzer:4 min.Connect the middle pin (Common) of the Slideswitch to Arduino pin 11, and its left 
  pin (Terminal 1) to the breadboard - rail. Place the LED on the breadboard, connect its Cathode (straight leg) to the - rail, and connect
  its Anode (bent leg) through the 220 Ω resistor to Arduino pin 12. Finally, connect the Piezo buzzer Positive terminal to Arduino pin 13 
  and its Negative terminal to the - rail.

7. Add the Code and Test the Simulation:
   7.Add the Code and Test the Simulation:3 min.Click Code in the top toolbar, switch the edit mode dropdown from Blocks to Text, and paste
   the Arduino sketch provided earlier. Click Serial Monitor at the bottom of the code panel to view system messages, then press
   Start Simulation.

8. The code used ( Ashim Dawa helped me with the developemt and cross checking the code to see if the components work or not)
   #include <Keypad.h>
#include <Servo.h>

const int SERVO = 10;
const int LED = 12;
const int BUZZER = 13;

Servo lockServo;
bool alarmActive = false;
bool isLocked = true;

String password = "1234";
String enteredPIN = "";

unsigned long previousTime = 0;
bool alarmState = false;

const byte ROWS = 4, COLS = 4;

char keys[ROWS][COLS] = {
  {'1','2','3','A'},
  {'4','5','6','B'},
  {'7','8','9','C'},
  {'*','0','#','D'}
};

byte rowPins[ROWS] = {9, 8, 7, 6};
byte colPins[COLS] = {5, 4, 3, 2};

Keypad keypad = Keypad(
  makeKeymap(keys), rowPins, colPins, ROWS, COLS
);

void setup() {
  Serial.begin(9600);

  lockServo.attach(SERVO);
  lockServo.write(0);

  pinMode(LED, OUTPUT);
  pinMode(BUZZER, OUTPUT);

  // Startup alert: one short beep
  tone(BUZZER, 1500, 200);

  Serial.println("SMART DOOR LOCK READY");
  Serial.println("Enter PIN followed by #");
}

void loop() {

  // Repeating alarm for incorrect PIN
  if (alarmActive && millis() - previousTime >= 300) {
    previousTime = millis();
    alarmState = !alarmState;

    digitalWrite(LED, alarmState);

    if (alarmState)
      tone(BUZZER, 2000);
    else
      noTone(BUZZER);
  }

  char key = keypad.getKey();

  if (key) {
    if (!alarmActive)
      tone(BUZZER, 1000, 80);

    if (key == '*') {
      enteredPIN = "";
      Serial.println("PIN CLEARED");
    }

    else if (key == '#') {
      checkPIN();
    }

    else if (key >= '0' && key <= '9') {
      if (enteredPIN.length() < 4) {
        enteredPIN += key;
        Serial.println("Digit entered");
      }
    }
  }
}

void checkPIN() {

  if (enteredPIN == password) {
    Serial.println("ACCESS GRANTED!");

    alarmActive = false;
    alarmState = false;

    noTone(BUZZER);
    digitalWrite(LED, LOW);

    isLocked = false;
    lockServo.write(90);

    tone(BUZZER, 1500, 300);
    Serial.println("DOOR UNLOCKED");
  }

  else {
    Serial.println("ACCESS DENIED!");
    Serial.println("SECURITY ALERT!");

    alarmActive = true;
    previousTime = millis();
    alarmState = false;
  }

  enteredPIN = "";
}
  
