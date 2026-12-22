# EV-GAURD
Predictive EV Battery Thermal and Cell-Degradation Prevention System using ESP32, INA219, DS18B20, DCIR estimation and real-time battery monitoring.
#define TEMP_LIMIT 45.0
#define TEMP_CRITICAL 55.0

float voltage = 11.8;
float current = 1.5;
float temperature = 30.0;

float baselineDCIR = 0.20;
float dcir = 0.20;

String batteryStatus;

unsigned long previousMillis = 0;

void setup() {
  Serial.begin(115200);
  delay(1000);

  Serial.println("========================");
  Serial.println("     EV-GUARD SYSTEM");
  Serial.println("========================");
  Serial.println("Simulation Started");
}

void loop() {

  // Simulated battery readings
  voltage = 11.8;
  current = random(100, 300) / 100.0;
  temperature = random(300, 600) / 10.0;

  // Simulated DCIR estimation
  float deltaV = 0.30;
  float deltaI = 1.50;

  dcir = abs(deltaV / deltaI);

  // Battery protection decision
  if (temperature > TEMP_CRITICAL ||
      dcir > 1.8 * baselineDCIR) {

    batteryStatus = "LIMP-HOME";
  }

  else if (temperature >= TEMP_LIMIT ||
           dcir >= 1.3 * baselineDCIR) {

    batteryStatus = "CAUTION";
  }

  else {

    batteryStatus = "NORMAL";
  }

  // Display simulated information
  Serial.println("\n----- EV BATTERY STATUS -----");

  Serial.print("Voltage: ");
  Serial.print(voltage);
  Serial.println(" V");

  Serial.print("Current: ");
  Serial.print(current);
  Serial.println(" A");

  Serial.print("Temperature: ");
  Serial.print(temperature);
  Serial.println(" C");

  Serial.print("DCIR: ");
  Serial.print(dcir);
  Serial.println(" Ohm");

  Serial.print("Battery Status: ");
  Serial.println(batteryStatus);

  Serial.println("-----------------------------");

  delay(2000);
}
