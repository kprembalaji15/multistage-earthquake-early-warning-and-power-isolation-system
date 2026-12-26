#include <Wire.h>   
#include <Adafruit_Sensor.h>   
#include <Adafruit_ADXL345_U.h>  
#include <ESP8266WiFi.h> 
#include <WiFiClientSecure.h>

// --- ADDED FOR THINGSBOARD ---
#include <PubSubClient.h>
#include <ArduinoJson.h>
  
// --- WIFI CONFIGURATION ---  
const char* ssid = "";  
const char* password = "";  
 
// --- TELEGRAM CONFIGURATION --- 
const char* botToken = ""; 
const char* chatID = ""; 

// --- ADDED FOR THINGSBOARD ---
const char* tbToken = "";
const char* mqtt_server = "";

WiFiClient espClient;
PubSubClient mqttClient(espClient);
   
// --- PIN DEFINITIONS ---   
#define BUZZER_PIN 14 // D5    
#define RELAY_PIN  12 // D6    
   
// --- THRESHOLDS (Adjust based on your testing) ---   
const int P_WAVE_LIMIT = 10;     
const int S_WAVE_LIMIT = 20;     
   
// --- OBJECTS ---   
Adafruit_ADXL345_Unified accel = Adafruit_ADXL345_Unified(12345);    
WiFiClientSecure secured_client; 
   
int quakeCount = 0;    
bool alarmActive = false;    
unsigned long lastAlarmTime = 0;    
   
void setup() {    
  Serial.begin(9600);    
      
  pinMode(BUZZER_PIN, OUTPUT);    
  pinMode(RELAY_PIN, OUTPUT);    
  digitalWrite(RELAY_PIN, LOW); // Default: Green LED ON (NC)    
  
  // --- CONNECT TO WIFI ---  
  WiFi.begin(ssid, password);  
  Serial.print("Connecting to WiFi");  
  
  while (WiFi.status() != WL_CONNECTED) {  
    delay(500);  
    Serial.print(".");  
  }  
  
  Serial.println();  
  Serial.println("WiFi connected!");  
  Serial.print("IP Address: ");  
  Serial.println(WiFi.localIP());  
      
  // 1. Initialize Sensor   
  if(!accel.begin()) {    
    Serial.println("ADXL345 not found!");    
    while(1);    
  }    
  accel.setRange(ADXL345_RANGE_16_G);  
 
  // 2. Setup Telegram 
  secured_client.setInsecure(); 

  // --- ADDED FOR THINGSBOARD ---
  mqttClient.setServer(mqtt_server, 1883);
}   
   
// --- ADDED FOR THINGSBOARD ---
void reconnect() {
  while (!mqttClient.connected()) {
    if (mqttClient.connect("ESP8266_Quake_Station", tbToken, NULL)) {
      Serial.println("Connected to ThingsBoard");
    } else {
      delay(5000);
    }
  }
}

void loop() {    

  // --- ADDED FOR THINGSBOARD ---
  if (!mqttClient.connected()) reconnect();
  mqttClient.loop();
   
  // READ SENSOR  
  sensors_event_t event;    
  accel.getEvent(&event);    
      
  // Calculate Magnitude  
  int vibration = abs(event.acceleration.x) + abs(event.acceleration.y) + abs(event.acceleration.z);    

  // --- ADDED FOR THINGSBOARD ---
  StaticJsonDocument<128> doc;
  doc["vibration"] = vibration;
  doc["quakes"] = quakeCount;
  doc["status"] = alarmActive ? "ALARM" : "SAFE";

  char buffer[128];
  serializeJson(doc, buffer);
  mqttClient.publish("v1/devices/me/telemetry", buffer);
   
  // ALARM LOGIC  
  if (vibration >= S_WAVE_LIMIT) {    
    if (digitalRead(RELAY_PIN) == LOW) {    
      digitalWrite(RELAY_PIN, HIGH); // Switch to Red LED (NO)    
      sendTelegram("🚨 EMERGENCY: S-Wave detected! Power cut activated.");    
      alarmActive = true;    
      lastAlarmTime = millis();    
    }    
  }     
  else if (vibration >= P_WAVE_LIMIT && !alarmActive) {    
    quakeCount++;    
    alarmActive = true;    
    lastAlarmTime = millis();    
        
    // Alert sequence  
    digitalWrite(BUZZER_PIN, HIGH);    
    sendTelegram("⚠️ WARNING: P-Wave detected. Tremors starting...");    
    delay(1000);    
    digitalWrite(BUZZER_PIN, LOW);    
  }    
   
  // AUTO-RESET (After 60 seconds of quiet)   
  if (alarmActive && (millis() - lastAlarmTime > 60000)) {    
    alarmActive = false;    
    digitalWrite(RELAY_PIN, LOW); // Back to Green LED    
    Serial.println("System Reset to Normal");    
  }    
   
  delay(200); // 5 samples per second for a smooth live graph  
} 
 
// --- TELEGRAM FUNCTION --- 
void sendTelegram(String message) {  
  message.replace(" ", "%20");  
  String url = "/bot" + String(botToken) + "/sendMessage?chat_id=" + String(chatID) + "&text=" + message;  
    
  if (secured_client.connect("api.telegram.org", 443)) {  
    secured_client.print(String("GET ") + url + " HTTP/1.1\r\n" +  
                         "Host: api.telegram.org\r\n" +  
                         "Connection: close\r\n\r\n");  
  }  
}
