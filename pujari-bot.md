1. * #include <Servo.h>
#include <SoftwareSerial.h>
#include <DFRobotDFPlayerMini.h>

// --- PIN DEFINITIONS ---
// Motor Driver L298N
#define ENA 9
#define IN1 8
#define IN2 7
#define IN3 6
#define IN4 5
#define ENB 3

// Sensors
#define IR_LEFT A0
#define IR_RIGHT A1
#define TRIG_PIN 12
#define ECHO_PIN 13

// Actuators
#define RELAY_DIYA 4
#define SERVO_BELL_PIN 10
#define SERVO_AARTI_PIN 11

Servo bellServo;
Servo aartiServo;
SoftwareSerial mySoftwareSerial(2, 1); // RX, TX for DFPlayer
DFRobotDFPlayerMini myDFPlayer;

int ref1 = 500; // Reference value for IR sensor - YOU CAN CHANGE THIS

void setup() {
  Serial.begin(9600);
  mySoftwareSerial.begin(9600);
  
  // Motor Pins
  pinMode(IN1, OUTPUT); pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT); pinMode(IN4, OUTPUT);
  pinMode(ENA, OUTPUT); pinMode(ENB, OUTPUT);
  
  // Sensor Pins
  pinMode(IR_LEFT, INPUT);
  pinMode(IR_RIGHT, INPUT);
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(RELAY_DIYA, OUTPUT);
  
  bellServo.attach(SERVO_BELL_PIN);
  aartiServo.attach(SERVO_AARTI_PIN);
  
  digitalWrite(RELAY_DIYA, LOW);
  bellServo.write(0);
  aartiServo.write(90);
  
  // DFPlayer Init
  if (myDFPlayer.begin(mySoftwareSerial)) {
    myDFPlayer.volume(25);
    Serial.println("Puja Bot Ready");
  }
  
  // Initial reference check like your C program
  int num1 = analogRead(IR_LEFT);
  if (num1 > ref1) {
    Serial.print("IR Value "); Serial.print(num1);
    Serial.print(" is greater than ref "); Serial.println(ref1);
  } else {
    Serial.print("IR Value "); Serial.print(num1);
    Serial.print(" is lesser than ref "); Serial.println(ref1);
  }
}

void loop() {
  int distance = getDistance();
  
  // Obstacle Stop - Safety
  if (distance < 20) {
    stopBot();
    performAarti(); // When obstacle/person detected, do aarti
    return;
  }
  
  int leftVal = analogRead(IR_LEFT);
  int rightVal = analogRead(IR_RIGHT);
  
  // Simple Line Follower Logic
  if (leftVal > ref1 && rightVal > ref1) {
    moveForward();
  } else if (leftVal < ref1 && rightVal > ref1) {
    turnLeft();
  } else if (leftVal > ref1 && rightVal < ref1) {
    turnRight();
  } else {
    stopBot();
  }
}

// --- FUNCTIONS ---
long getDistance() {
  digitalWrite(TRIG_PIN, LOW); delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH); delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  long duration = pulseIn(ECHO_PIN, HIGH);
  return duration * 0.034 / 2;
}

void moveForward() {
  digitalWrite(IN1, HIGH); digitalWrite(IN2, LOW);
  digitalWrite(IN3, HIGH); digitalWrite(IN4, LOW);
  analogWrite(ENA, 180); analogWrite(ENB, 180);
}

void turnLeft() {
  digitalWrite(IN1, LOW); digitalWrite(IN2, HIGH);
  digitalWrite(IN3, HIGH); digitalWrite(IN4, LOW);
  analogWrite(ENA, 150); analogWrite(ENB, 150);
}

void turnRight() {
  digitalWrite(IN1, HIGH); digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW); digitalWrite(IN4, HIGH);
  analogWrite(ENA, 150); analogWrite(ENB, 150);
}

void stopBot() {
  digitalWrite(IN1, LOW); digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW); digitalWrite(IN4, LOW);
}

void performAarti() {
  stopBot();
  Serial.println("Performing Aarti...");
  
  // 1. Light Diya
  digitalWrite(RELAY_DIYA, HIGH);
  
  // 2. Play Mantra (Track 001.mp3 in SD card)
  myDFPlayer.play(1);
  
  // 3. Ring Bell 3 times
  for(int i=0; i<3; i++) {
    bellServo.write(90); delay(300);
    bellServo.write(0); delay(300);
  }
  
  // 4. Rotate Aarti Thali (Servo sweep)
  for(int i=0; i<2; i++) {
    for(int pos=60; pos<=120; pos++) { aartiServo.write(pos); delay(20); }
    for(int pos=120; pos>=60; pos--) { aartiServo.write(pos); delay(20); }
  }
  
  delay(5000); // Play for 5 sec
  digitalWrite(RELAY_DIYA, LOW);
  myDFPlayer.stop();
  aartiServo.write(90);
}