Fire Fighting is an important but dangerous occupation. Robots are designed to find a fire, before it rages out of control, could one day work with fire fighters greatly reducing the risk of injury to victims. l Fire Fighting Robot Competition is a contest purposely to simulate the real-world operation of an autonomous robot rescuing 10 victims (table tennis balls) and stop 5 fires (emergency candles) in a house within three minutes. The robot development is consisting of three elements which is the hardware, electronic, and programming. The robot have three DC motor, two for driving system and another single DC motor for ball suction subsystem and the fire blowing subsystem. Various sensors are also interfaced with Arduino as a feedback to the robot such as photoelectric sensors, fiber optic sensor and RGB color sensors. LCD display also gives the graphical information of the robot status to the user. For the programming part, C++ language is used to determine the robot action gain from the sensors input.
#define SENSOR_PIN 2
#define BUZZER_PIN 3
#define RELAY_PIN 4
#define SPRINKLER_START_DELAY 5000   // 5 seconds
#define SPRINKLER_ON_TIME 3000       // 3 seconds Sprinkler on time

unsigned long previousTime = millis();

void setup()
{
  pinMode(RELAY_PIN, OUTPUT);
  pinMode(SENSOR_PIN, INPUT);
}

void loop()
{
  // If there is fire then the sensor value will be LOW else the value will be HIGH
  int sensorValue = digitalRead(SENSOR_PIN);

  // There is fire
  if (sensorValue == LOW)
  {
    analogWrite(BUZZER_PIN, 50);   // Turn on buzzer

    if (millis() - previousTime > SPRINKLER_START_DELAY) // We will wait for few seconds before sprinkler can be started once fire is detected.
    {
      digitalWrite(RELAY_PIN, LOW);   // Relay is low level triggered relay so we need to write LOW to switch on the light
      delay(SPRINKLER_ON_TIME);       // Keep sprinkler on for sometime.
    }
  }
  else
  {
    analogWrite(BUZZER_PIN, 0);
    digitalWrite(RELAY_PIN, HIGH);
    previousTime = millis();
  }
}
