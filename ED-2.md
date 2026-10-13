#include <Servo.h>
#include <SoftwareSerial.h>
#include <DFRobotDFPlayerMini.h>

Servo diyaServo;
SoftwareSerial mp3(2, 4);
DFRobotDFPlayerMini player;

#define M1 8
#define M2 7
#define M3 6
#define M4 5
#define EN1 9
#define EN2 3
#define TRIG 12
#define ECHO 13
#define LIGHT 11
#define BATT A0

int speedPWM = 180;

void setup() {
  Serial.begin(9600);
  mp3.begin(9600);
  pinMode(M1, OUTPUT); pinMode(M2, OUTPUT);
  pinMode(M3, OUTPUT); pinMode(M4, OUTPUT);
  pinMode(EN1, OUTPUT); pinMode(EN2, OUTPUT);
  pinMode(LIGHT, OUTPUT);
  pinMode(TRIG, OUTPUT); pinMode(ECHO, INPUT);
  diyaServo.attach(10);
  player.begin(mp3);
  player.volume(20);
  diyaServo.write(90);
}

void loop() {
  // Obstacle Detection - Using ultra sonic sensor
  if (getDist() < 25) { stopBot(); giveWarning(); return; }
  
  // Check command from voice/touch input
  if (Serial.available()) {
    String c = Serial.readString(); c.trim();
    if (c == "start") concept1();
    if (c == "forward") forward();
    if (c == "back") backward();
    if (c == "left") left();
    if (c == "right") right();
    if (c == "stop") stopBot();
  }
}

void concept1() {
  // 1. Turn on the light + Diya performance
  digitalWrite(LIGHT, HIGH);
  // 2. Playing mantras
  player.play(1);
  // 3. Diya handling movements
  for(int i=0;i<3;i++){ diyaServo.write(60); delay(500); diyaServo.write(120); delay(500); }
  diyaServo.write(90);
  // 4. Carry while travelling - forward backward movement
  forward(); delay(2000); backward(); delay(1000); stopBot();
  // 5. Power management - rechargeable battery
  digitalWrite(LIGHT, LOW);
  player.stop();
}

void forward() {
  digitalWrite(M1, HIGH); digitalWrite(M2, LOW);
  digitalWrite(M3, HIGH); digitalWrite(M4, LOW);
  analogWrite(EN1, speedPWM); analogWrite(EN2, speedPWM);
}
void backward() {
  digitalWrite(M1, LOW); digitalWrite(M2, HIGH);
  digitalWrite(M3, LOW); digitalWrite(M4, HIGH);
  analogWrite(EN1, speedPWM); analogWrite(EN2, speedPWM);
}
void left() {
  digitalWrite(M1, LOW); digitalWrite(M2, HIGH);
  digitalWrite(M3, HIGH); digitalWrite(M4, LOW);
  analogWrite(EN1, speedPWM); analogWrite(EN2, speedPWM);
  delay(500); stopBot();
}
void right() {
  digitalWrite(M1, HIGH); digitalWrite(M2, LOW);
  digitalWrite(M3, LOW); digitalWrite(M4, HIGH);
  analogWrite(EN1, speedPWM); analogWrite(EN2, speedPWM);
  delay(500); stopBot();
}
void stopBot() {
  digitalWrite(M1, LOW); digitalWrite(M2, LOW);
  digitalWrite(M3, LOW); digitalWrite(M4, LOW);
}
long getDist() {
  digitalWrite(TRIG, LOW); delayMicroseconds(2);
  digitalWrite(TRIG, HIGH); delayMicroseconds(10);
  digitalWrite(TRIG, LOW);
  long d = pulseIn(ECHO, HIGH);
  d = d*0.034/2;
  if(d==0) return 999;
  return d;
}
void giveWarning() { Serial.println("Obstacle Detected!"); }