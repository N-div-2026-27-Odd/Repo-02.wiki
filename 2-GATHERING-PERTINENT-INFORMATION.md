
#include <ESP32Servo.h>

// Pin configuration
const int servoAartiPin = 18;
const int servoMaterialPin = 19;
const int trigPin = 5;
const int echoPin = 4;
const int bellPin = 23;

// Servo objects
Servo aartiServo;
Servo materialServo;

// Variables
long duration;
int distance;

void setup() {
  Serial.begin(115200);

  aartiServo.attach(servoAartiPin);
  materialServo.attach(servoMaterialPin);

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(bellPin, OUTPUT);

  aartiServo.write(90);
  materialServo.write(90);
  digitalWrite(bellPin, LOW);

  Serial.println("Poojari Bot Ready");
}

int getDistance() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);

  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH, 30000);

  if (duration == 0) {
    return 999;
  }

  return duration * 0.034 / 2;
}

void ringBell() {
  for (int i = 0; i < 3; i++) {
    digitalWrite(bellPin, HIGH);
    delay(200);
    digitalWrite(bellPin, LOW);
    delay(300);
  }
}

void performAarti() {
  for (int angle = 60; angle <= 120; angle += 5) {
    aartiServo.write(angle);
    delay(100);
  }

  for (int angle = 120; angle >= 60; angle -= 5) {
    aartiServo.write(angle);
    delay(100);
  }

  aartiServo.write(90);
}

void arrangeMaterial() {
  materialServo.write(45);
  delay(500);
  materialServo.write(90);
  delay(500);
}

void loop() {
  distance = getDistance();

  Serial.print("Distance: ");
  Serial.println(distance);

  if (distance > 15) {
    arrangeMaterial();
    ringBell();
    performAarti();
    delay(2000);
  } else {
    aartiServo.write(90);
    materialServo.write(90);
    digitalWrite(bellPin, LOW);
    Serial.println("Obstacle detected - Bot paused");
    delay(500);
  }
}
