# HomeControl

#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SH110X.h>

// ===== OLED =====
#define SDA_PIN 21
#define SCL_PIN 22
#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
Adafruit_SH1106G display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);
#define OLED_ADDR 0x3C

// ===== PIR =====
#define PIR_PIN 27

// ===== RELAY =====
// غيّرها إذا انت موصل IN1 على رجل ثانية
#define RELAY1_PIN 26

// ===== TIMER =====
unsigned long lastMotionTime = 0;
const unsigned long HOLD_TIME = 30000; // 30 ثانية

bool isOn = false;

void showStatus(const char* txt) {
  display.clearDisplay();
  display.setTextSize(2);
  display.setTextColor(SH110X_WHITE);
  display.setCursor(0, 20);
  display.println(txt);
  display.display();
}

void setup() {
  Serial.begin(115200);

  pinMode(PIR_PIN, INPUT);

  pinMode(RELAY1_PIN, OUTPUT);
  digitalWrite(RELAY1_PIN, HIGH); // Relay OFF (اغلب موديلات الريليه Active LOW)

  Wire.begin(SDA_PIN, SCL_PIN);

  if (!display.begin(OLED_ADDR, true)) {
    Serial.println("OLED begin FAILED");
    while (1) {}
  }

  showStatus("READY");
  Serial.println("System READY");
}

void loop() {
  int motion = digitalRead(PIR_PIN);
  unsigned long now = millis();

  // إذا في حركة: فعّل وحدث آخر وقت حركة
  if (motion == HIGH) {
    lastMotionTime = now;

    if (!isOn) {
      isOn = true;
      digitalWrite(RELAY1_PIN, LOW);  // Relay ON
      showStatus("ON");
      Serial.println("Motion -> ON");
    }
  }

  // إذا ON وما صار أي حركة لمدة 30 ثانية: طفي
  if (isOn && (now - lastMotionTime >= HOLD_TIME)) {
    isOn = false;
    digitalWrite(RELAY1_PIN, HIGH); // Relay OFF
    showStatus("OFF");
    Serial.println("No motion 30s -> OFF");
  }

  delay(50);
}