#include <Servo.h>

// ---------- TEAM 02 - POOJARI BOT ----------
// Problem Definition Implementation

// PIN CONFIGURATION
#define MOTOR_AARTI_1 8    // Motor for Aarti rotation
#define MOTOR_AARTI_2 7    // L298N
#define MOTOR_BELL_1 6     // Motor / Servo for Bell
#define ENABLE_A 9         // Speed control

#define RELAY_DIYA 4       // Relay for Diya / Light
#define BUZZER 5           // For bell sound / mantra indication

#define IR_SENSOR A0       // Position sensor - detects thali position
#define ULTRASONIC_TRIG 12 // Obstacle detection - Safety constraint
#define ULTRASONIC_ECHO 13

Servo aartiServo;  // Servo for Aarti thali circular motion
Servo bellServo;   // Servo for Bell ringing

// Timing variables - Q7: Why timing is important
int aartiDuration = 10000; // 10 sec aarti
int bellDelay = 500;
int ritualGap = 2000;

void setup() {
  Serial.begin(9600);
  Serial.println("Team 02 - Poojari Bot Starting...");

  // Motor setup - Q4 & Q14
  pinMode(MOTOR_AARTI_1, OUTPUT);
  pinMode(MOTOR_AARTI_2, OUTPUT);
  pinMode(MOTOR_BELL_1, OUTPUT);
  pinMode(ENABLE_A, OUTPUT);
  
  // Actuator setup - Q17
  pinMode(RELAY_DIYA, OUTPUT);
  pinMode(BUZZER, OUTPUT);
  
  // Sensor setup - Q20: Can sensors be added?
  pinMode(IR_SENSOR, INPUT);
  pinMode(ULTRASONIC_TRIG, OUTPUT);
  pinMode(ULTRASONIC_ECHO, INPUT);

  aartiServo.attach(10);
  bellServo.attach(11);
  
  // Initial safe position - Q15 Safety constraint
  aartiServo.write(90); // Center
  bellServo.write(0);
  digitalWrite(RELAY_DIYA, LOW);
  stopAll();
  
  Serial.println("System Ready - Waiting for safety check");
}

void loop() {
  // Q10: Major constraint - Safety check
  if (isSafeToOperate() == false) {
    Serial.println("SAFETY ALERT: Obstacle detected! Stopping.");
    stopAll();
    return; // Don't perform ritual if not safe
  }

  // Q13: Can work continuously for programmed rituals
  performCompleteRitual();
  
  delay(ritualGap); // Wait before next cycle
}

// ---------- CORE RITUAL FUNCTIONS ----------

// Q2: What rituals can perform - Aarti and offering rituals
void performCompleteRitual() {
  Serial.println("--- Starting Ritual ---");
  
  // 1. Light Diya - Q5 & Q6: Consistency and reduce manual effort
  lightDiya();
  
  // 2. Ring Bell - Proper timing - Q7
  ringBell(3); // Ring 3 times
  
  // 3. Perform Aarti - Q3: Microcontroller controls coordination
  performAartiMotion();
  
  // 4. Offering movement (forward/back)
  performOffering();
  
  // 5. End ritual
  stopAll();
  Serial.println("--- Ritual Complete ---");
}

// Q7: Timing important - Each step in required time
void performAartiMotion() {
  Serial.println("Performing Aarti - Circular Motion");
  digitalWrite(MOTOR_AARTI_1, HIGH);
  digitalWrite(MOTOR_AARTI_2, LOW);
  analogWrite(ENABLE_A, 150); // Q14: Controls direction & speed
  
  // Servo also does circular aarti for accuracy - Q11
  unsigned long start = millis();
  while (millis() - start < aartiDuration) {
    // Check safety continuously - Q15
    if (!isSafeToOperate()) { break; }
    
    for (int pos = 60; pos <= 120; pos++) {
      aartiServo.write(pos);
      delay(15);
    }
    for (int pos = 120; pos >= 60; pos--) {
      aartiServo.write(pos);
      delay(15);
    }
  }
  aartiServo.write(90);
}

void ringBell(int times) {
  Serial.print("Ringing Bell "); Serial.print(times); Serial.println(" times");
  for (int i = 0; i < times; i++) {
    // Q17: Actuators convert electrical signal to physical movement
    bellServo.write(90); // Hit bell
    digitalWrite(BUZZER, HIGH);
    delay(bellDelay);
    bellServo.write(0); // Back
    digitalWrite(BUZZER, LOW);
    delay(bellDelay);
  }
}

void performOffering() {
  Serial.println("Offering movement");
  // Forward movement for offering
  digitalWrite(MOTOR_AARTI_1, HIGH);
  digitalWrite(MOTOR_AARTI_2, LOW);
  analogWrite(ENABLE_A, 100);
  delay(1000);
  stopAll();
  delay(500);
  // Backward
  digitalWrite(MOTOR_AARTI_1, LOW);
  digitalWrite(MOTOR_AARTI_2, HIGH);
  analogWrite(ENABLE_A, 100);
  delay(1000);
  stopAll();
}

void lightDiya() {
  Serial.println("Diya ON");
  digitalWrite(RELAY_DIYA, HIGH); // Q19: Backup power - Relay can work on battery
}

void stopAll() {
  digitalWrite(MOTOR_AARTI_1, LOW);
  digitalWrite(MOTOR_AARTI_2, LOW);
  digitalWrite(RELAY_DIYA, LOW);
  analogWrite(ENABLE_A, 0);
}

// ---------- SAFETY & CONSTRAINTS ----------

// Q10, Q15: Safety constraint - Moving parts and obstacles
bool isSafeToOperate() {
  long distance = getDistance();
  int irValue = analogRead(IR_SENSOR);
  
  // Q20: Sensors detect position & obstacles
  if (distance > 0 && distance < 15) { // Object too close <15cm
    return false;
  }
  // If IR detects abnormal position
  if (irValue < 100) { // Example threshold
    // Could add logic for position error
  }
  return true;
}

long getDistance() {
  digitalWrite(ULTRASONIC_TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(ULTRASONIC_TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(ULTRASONIC_TRIG, LOW);
  long duration = pulseIn(ULTRASONIC_ECHO, HIGH, 30000);
  long dist = duration * 0.034 / 2;
  if (dist == 0) dist = 999; // No obstacle
  return dist;
}