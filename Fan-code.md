C++ Fan Code


``` cpp
// Fan code
// Relay is not working properly

#include <Wire.h> 
#include <LiquidCrystal_I2C.h>

// Set address to 0x27. If the screen is blank/blue, try 0x3F
LiquidCrystal_I2C lcd(0x3F, 16, 2);

const int RELAY_PIN = 9; // Matches the dark green wire in your diagram

void setup() {
  pinMode(RELAY_PIN, OUTPUT);
  lcd.init();
  lcd.backlight();
  
  lcd.setCursor(0, 0);
  lcd.print("Compost System");
}

void loop() {
  // --- FAN ON PHASE ---
  digitalWrite(RELAY_PIN, HIGH); 
  for (int i = 30; i > 0; i--) {
    lcd.setCursor(0, 1);
    lcd.print("Fan: ON  - ");
    lcd.print(i);
    lcd.print("s   "); 
    delay(1000);
  }

  // --- FAN REST PHASE ---
  digitalWrite(RELAY_PIN, LOW);  
  for (int i = 30; i > 0; i--) {
    lcd.setCursor(0, 1);
    lcd.print("Fan: REST - ");
    lcd.print(i);
    lcd.print("s   ");
    delay(1000);
  }
}`
```
