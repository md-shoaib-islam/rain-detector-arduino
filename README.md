#include <Servo.h>

Servo myServo;

int sensorPin = 2;
int servoPin = 5;   // Servo pin define
int lastState = HIGH;

void setup() {
  pinMode(sensorPin, INPUT_PULLUP);
  myServo.attach(servoPin);   // এখানে pin দিতে হবে
  myServo.write(90); // শুরুতে মাঝখানে
}

void loop() {
  int val = digitalRead(sensorPin);

  // পানি পড়লে → RIGHT
  if (val == LOW && lastState == HIGH) {
    myServo.write(0);
  }

  // পানি না থাকলে → LEFT
  if (val == HIGH && lastState == LOW) {
    myServo.write(180);
  }

  lastState = val;
  delay(50);
}# rain-detector-arduino
Automatic Rain Detector using Arduino Uno and Servo Motor
