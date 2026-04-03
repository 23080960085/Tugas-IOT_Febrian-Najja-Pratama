# SIMULASI SISTEM IOT - PERTEMUAN 5
## Smart Greenhouse Monitoring and Control System

---

## Deskripsi Sistem

Sistem yang akan dibuat adalah **Smart Greenhouse Monitoring and Control System** yang menggunakan Arduino Uno sebagai embedded system dengan berbagai sensor dan aktuator untuk mengoptimalkan kondisi pertumbuhan tanaman dalam greenhouse.

---

## Komponen Sistem

### Sensor Layer:
1. **DHT22** - Sensor suhu dan kelembaban udara
2. **Soil Moisture Sensor** - Sensor kelembaban tanah
3. **LDR (Light Dependent Resistor)** - Sensor intensitas cahaya
4. **Ultrasonic Sensor (HC-SR04)** - Sensor jarak untuk monitoring level air

### Embedded System:
1. **Arduino Uno** - Microcontroller utama
2. **LCD 16x2** - Display untuk monitoring lokal
3. **Buzzer** - Alarm system

### Aktuator Layer:
1. **Relay Module 4 Channel** - Control perangkat AC
2. **Water Pump** - Sistem penyiraman otomatis
3. **DC Fan** - Ventilasi dan pendingin
4. **LED Grow Light** - Sistem pencahayaan tanaman

---

## Diagram Sistem

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   SENSOR LAYER  │    │  EMBEDDED SYSTEM│    │  ACTUATOR LAYER │
├─────────────────┤    ├─────────────────┤    ├─────────────────┤
│ DHT22           │───▶│ Arduino Uno     │───▶│ Water Pump      │
│ Soil Moisture   │    │ + LCD Display   │    │ DC Fan          │
│ LDR             │    │ + Buzzer        │    │ LED Grow Light  │
│ Ultrasonic      │    │                 │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

---

## Skema Koneksi (Tinkercad/Wokwi)

### Pin Configuration Arduino Uno:

```
Digital Pins:
- Pin 2 → DHT22 Data
- Pin 3 → Soil Moisture Sensor Analog Output (via A0)
- Pin 4 → LDR Analog Output (via A1)
- Pin 5 → Ultrasonic Trig
- Pin 6 → Ultrasonic Echo
- Pin 7 → Relay 1 (Water Pump)
- Pin 8 → Relay 2 (DC Fan)
- Pin 9 → Relay 3 (LED Grow Light)
- Pin 10 → Buzzer
- Pin 11 → LCD RS
- Pin 12 → LCD E
- Pin 13 → LCD D4
- Pin A0 (14) → LCD D5
- Pin A1 (15) → LCD D6
- Pin A2 (16) → LCD D7

Analog Pins:
- A0 → Soil Moisture Sensor
- A1 → LDR Sensor

Power:
- 5V → Sensor Power, LCD Power
- GND → Common Ground
- 9V Battery → Arduino Power (untuk simulasi portable)
```

---

## Kode Program Arduino

```cpp
#include <LiquidCrystal.h>
#include <DHT.h>

// Pin Definitions
#define DHTPIN 2
#define DHTTYPE DHT22
#define SOIL_MOISTURE_PIN A0
#define LDR_PIN A1
#define TRIG_PIN 5
#define ECHO_PIN 6
#define WATER_PUMP_RELAY 7
#define FAN_RELAY 8
#define LED_RELAY 9
#define BUZZER_PIN 10

// LCD Pin Configuration
LiquidCrystal lcd(11, 12, 13, A0, A1, A2);

// DHT Object
DHT dht(DHTPIN, DHTTYPE);

// Variables
float temperature = 0;
float humidity = 0;
int soilMoisture = 0;
int lightIntensity = 0;
int waterLevel = 0;

// Threshold Values
const float TEMP_HIGH = 30.0;    // °C
const float TEMP_LOW = 20.0;     // °C
const float HUMIDITY_LOW = 40.0; // %
const int SOIL_MOISTURE_LOW = 300; // Analog value
const int LIGHT_LOW = 400;       // Analog value
const int WATER_LEVEL_LOW = 10;  // cm

// Timing Variables
unsigned long previousMillis = 0;
const long interval = 2000; // Read sensors every 2 seconds

void setup() {
  Serial.begin(9600);
  
  // Initialize LCD
  lcd.begin(16, 2);
  lcd.print("Smart Greenhouse");
  lcd.setCursor(0, 1);
  lcd.print("Initializing...");
  delay(2000);
  
  // Initialize Pins
  pinMode(WATER_PUMP_RELAY, OUTPUT);
  pinMode(FAN_RELAY, OUTPUT);
  pinMode(LED_RELAY, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  
  // Initialize Relays (OFF)
  digitalWrite(WATER_PUMP_RELAY, HIGH);
  digitalWrite(FAN_RELAY, HIGH);
  digitalWrite(LED_RELAY, HIGH);
  
  // Initialize DHT
  dht.begin();
  
  // Test Buzzer
  tone(BUZZER_PIN, 1000, 200);
  delay(300);
  tone(BUZZER_PIN, 1500, 200);
  
  lcd.clear();
  Serial.println("Smart Greenhouse System Started");
}

void loop() {
  unsigned long currentMillis = millis();
  
  if (currentMillis - previousMillis >= interval) {
    previousMillis = currentMillis;
    
    // Read all sensors
    readSensors();
    
    // Display data on LCD
    displayData();
    
    // Control actuators based on sensor data
    controlSystem();
    
    // Send data to Serial for monitoring
    sendDataToSerial();
  }
}

void readSensors() {
  // Read DHT22
  temperature = dht.readTemperature();
  humidity = dht.readHumidity();
  
  // Read Soil Moisture
  soilMoisture = analogRead(SOIL_MOISTURE_PIN);
  
  // Read Light Intensity
  lightIntensity = analogRead(LDR_PIN);
  
  // Read Water Level
  waterLevel = readWaterLevel();
  
  // Check for sensor errors
  if (isnan(temperature) || isnan(humidity)) {
    Serial.println("Failed to read from DHT sensor!");
    temperature = 0;
    humidity = 0;
  }
}

int readWaterLevel() {
  // Send ultrasonic pulse
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  
  // Read echo
  long duration = pulseIn(ECHO_PIN, HIGH);
  
  // Calculate distance (cm)
  int distance = duration * 0.034 / 2;
  
  return distance;
}

void displayData() {
  lcd.clear();
  
  // Display temperature and humidity
  lcd.setCursor(0, 0);
  lcd.print("T:");
  lcd.print(temperature, 1);
  lcd.print("C H:");
  lcd.print(humidity, 0);
  lcd.print("%");
  
  // Display soil moisture and light
  lcd.setCursor(0, 1);
  lcd.print("S:");
  lcd.print(map(soilMoisture, 0, 1023, 0, 100));
  lcd.print("% L:");
  lcd.print(map(lightIntensity, 0, 1023, 0, 100));
  lcd.print("%");
  
  delay(2000);
  
  // Display water level and system status
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Water:");
  lcd.print(waterLevel);
  lcd.print("cm");
  
  lcd.setCursor(0, 1);
  lcd.print("System: ");
  if (checkSystemStatus()) {
    lcd.print("OK");
  } else {
    lcd.print("WARN");
    tone(BUZZER_PIN, 800, 100);
  }
  
  delay(2000);
}

void controlSystem() {
  // Temperature Control
  if (temperature > TEMP_HIGH) {
    digitalWrite(FAN_RELAY, LOW); // Turn ON fan
    Serial.println("Fan turned ON - High temperature");
  } else if (temperature < TEMP_LOW) {
    digitalWrite(FAN_RELAY, HIGH); // Turn OFF fan
    Serial.println("Fan turned OFF - Low temperature");
  }
  
  // Humidity Control
  if (humidity < HUMIDITY_LOW) {
    digitalWrite(WATER_PUMP_RELAY, LOW); // Turn ON water pump
    Serial.println("Water pump turned ON - Low humidity");
    delay(5000); // Water for 5 seconds
    digitalWrite(WATER_PUMP_RELAY, HIGH); // Turn OFF water pump
  }
  
  // Soil Moisture Control
  if (soilMoisture > SOIL_MOISTURE_LOW) { // Higher value = drier soil
    digitalWrite(WATER_PUMP_RELAY, LOW); // Turn ON water pump
    Serial.println("Water pump turned ON - Dry soil");
    delay(3000); // Water for 3 seconds
    digitalWrite(WATER_PUMP_RELAY, HIGH); // Turn OFF water pump
  }
  
  // Light Control
  if (lightIntensity > LIGHT_LOW) { // Higher value = lower light
    digitalWrite(LED_RELAY, LOW); // Turn ON grow light
    Serial.println("LED grow light turned ON - Low light");
  } else {
    digitalWrite(LED_RELAY, HIGH); // Turn OFF grow light
    Serial.println("LED grow light turned OFF - Sufficient light");
  }
  
  // Water Level Alert
  if (waterLevel > WATER_LEVEL_LOW) {
    tone(BUZZER_PIN, 1200, 500);
    Serial.println("WARNING: Low water level!");
    delay(1000);
  }
}

bool checkSystemStatus() {
  // Check if all parameters are within acceptable range
  bool tempOK = (temperature >= TEMP_LOW && temperature <= TEMP_HIGH);
  bool humidityOK = (humidity >= HUMIDITY_LOW);
  bool soilOK = (soilMoisture <= SOIL_MOISTURE_LOW);
  bool waterOK = (waterLevel <= WATER_LEVEL_LOW);
  
  return (tempOK && humidityOK && soilOK && waterOK);
}

void sendDataToSerial() {
  Serial.print("Temperature: ");
  Serial.print(temperature);
  Serial.print("°C, Humidity: ");
  Serial.print(humidity);
  Serial.print("%, Soil Moisture: ");
  Serial.print(map(soilMoisture, 0, 1023, 0, 100));
  Serial.print("%, Light: ");
  Serial.print(map(lightIntensity, 0, 1023, 0, 100));
  Serial.print("%, Water Level: ");
  Serial.print(waterLevel);
  Serial.println("cm");
}
```

---

## Cara Implementasi di Platform Simulasi

### 1. Tinkercad Implementation:

**Langkah-langkah:**
1. Buka Tinkercad Circuits (https://www.tinkercad.com/circuits)
2. Create new circuit
3. Drag Arduino Uno ke workspace
4. Tambahkan semua komponen sesuai daftar
5. Hubungkan komponen sesuai pin configuration
6. Copy paste kode program ke Arduino editor
7. Start simulation untuk testing

**Komponen di Tinkercad:**
- Arduino Uno
- DHT22 (atau DHT11 jika DHT22 tidak available)
- Soil Moisture Sensor
- Photoresistor (untuk LDR)
- Ultrasonic Sensor HC-SR04
- 4-Channel Relay Module
- DC Motor (untuk water pump)
- DC Fan
- LED (untuk grow light)
- Piezo Buzzer
- LCD 16x2
- Power supply dan resistors

### 2. Wokwi Implementation:

**Langkah-langkah:**
1. Buka Wokwi (https://wokwi.com)
2. Pilih Arduino simulation
3. Tambahkan komponen dari library
4. Wiring sesuai schematic
5. Upload kode program
6. Run simulation

**Keuntungan Wokwi:**
- More accurate simulation
- Better component library
- Real-time debugging
- Waveform analysis

---

## Scenario Testing

### Test Case 1: High Temperature Scenario
- **Kondisi:** Temperature > 30°C
- **Expected Response:** Fan turns ON
- **Monitoring:** LCD shows temperature and fan status

### Test Case 2: Dry Soil Scenario
- **Kondisi:** Soil moisture < 30%
- **Expected Response:** Water pump turns ON for 3 seconds
- **Monitoring:** LCD shows soil moisture percentage

### Test Case 3: Low Light Scenario
- **Kondisi:** Light intensity < 40%
- **Expected Response:** LED grow light turns ON
- **Monitoring:** LCD shows light level

### Test Case 4: Low Water Level Scenario
- **Kondisi:** Water level > 15cm
- **Expected Response:** Buzzer alarm
- **Monitoring:** LCD shows warning message

---

## Video Presentation Outline

### 1. Introduction (1 menit)
- Pengenalan sistem Smart Greenhouse
- Tujuan dan manfaat sistem
- Komponen utama yang digunakan

### 2. System Architecture (2 menit)
- Diagram blok sistem
- Penjelasan sensor layer, embedded system, dan actuator layer
- Alur data dan kontrol

### 3. Hardware Setup (3 menit)
- Demonstrasi wiring dan koneksi
- Penjelasan setiap komponen
- Pin configuration dan power supply

### 4. Software Implementation (2 menit)
- Penjelasan kode program
- Logic kontrol untuk setiap aktuator
- Threshold values dan decision making

### 5. Simulation Demo (4 menit)
- Running simulation di Tinkercad/Wokwi
- Demonstrasi berbagai scenario
- Monitoring melalui LCD dan Serial Monitor

### 6. Testing Results (2 menit)
- Hasil pengujian setiap scenario
- Performance metrics
- Reliability testing

### 7. Conclusion (1 menit)
- Ringkasan hasil
- Potential improvements
- Future development possibilities

---

## File yang Diperlukan untuk Pengumpulan

1. **File Simulasi:**
   - Tinkercad circuit link (.tinkercad file)
   - Atau Wokwi simulation link
   - Screenshot wiring diagram

2. **Kode Program:**
   - Arduino .ino file
   - Comments dan documentation

3. **Video Presentasi:**
   - MP4 format, 10-15 menit
   - Screen recording + voice explanation
   - Upload ke YouTube (Unlisted) atau Google Drive

4. **Documentation:**
   - Laporan sistem (ini)
   - Test results dan analysis
   - Schematic diagram

---

## GitHub Repository Structure

```
smart-greenhouse-iot/
├── README.md
├── src/
│   ├── smart_greenhouse.ino
│   └── libraries/
├── docs/
│   ├── system_documentation.md
│   ├── wiring_diagram.png
│   └── test_results.md
├── simulation/
│   ├── tinkercad_link.txt
│   └── wokwi_link.txt
├── video/
│   └── presentation_video.mp4
└── requirements.txt
```

---

## Expected Learning Outcomes

1. **Sensor Integration:** Memahami cara mengintegrasikan multiple sensor
2. **Actuator Control:** Mengimplementasikan kontrol logic untuk aktuator
3. **Embedded Programming:** Menulis kode untuk embedded systems
4. **System Design:** Merancang sistem IoT end-to-end
5. **Simulation Skills:** Menggunakan platform simulasi elektronik
6. **Problem Solving:** Troubleshooting dan debugging sistem
7. **Documentation:** Membuat dokumentasi teknis yang lengkap

---

## Tips untuk Presentasi Video

1. **Prepare Environment:** Pastikan simulasi berjalan smooth
2. **Clear Audio:** Gunakan microphone yang baik
3. **Screen Recording:** Gunakan software recording yang stabil
4. **Practice:** Rehearse presentation sebelum recording
5. **Visual Aids:** Gunakan zoom dan highlight untuk fokus
6. **Pacing:** Berikan jeda yang cukup untuk penjelasan
7. **Backup:** Simpan multiple versions dari video

---

## Deadline dan Pengumpulan

- **Video Presentasi:** Upload ke platform yang ditentukan
- **File Simulasi:** Share link Tinkercad/Wokwi
- **Kode Program:** Upload ke GitHub repository
- **Documentation:** Submit dalam format PDF

**Total Estimasi Waktu Pengerjaan:**
- Design dan planning: 2 jam
- Implementation di Tinkercad: 3 jam
- Testing dan debugging: 2 jam
- Video recording dan editing: 3 jam
- Documentation: 1 jam
- **Total: 11 jam**

---

*Catatan: Sistem ini dapat dikembangkan lebih lanjut dengan menambahkan fitur IoT connectivity menggunakan ESP32, cloud integration, dan mobile application untuk remote monitoring.*
