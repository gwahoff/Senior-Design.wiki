Temp Probe Code

``` cpp

// Temperature sensor Code

#include <OneWire.h>
#include <DallasTemperature.h>
#include <Wire.h> 
#include <LiquidCrystal_I2C.h>

// 1. Sensor Setup
#define ONE_WIRE_BUS 2
OneWire oneWire(ONE_WIRE_BUS);
DallasTemperature sensors(&oneWire);

// 2. LCD Setup (Address 0x27 is common, try 0x3F if it doesn't work)
LiquidCrystal_I2C lcd(0x3F, 16, 2); 

void setup(void) {
  Serial.begin(9600);
  sensors.begin();
  
  // Initialize LCD
  lcd.init();
  lcd.backlight();
  lcd.setCursor(0, 0);
  lcd.print("Temp Monitor");
  delay(2000);
  lcd.clear();
}

void loop(void) { 
  sensors.requestTemperatures(); 
  float tempC = sensors.getTempCByIndex(0);
  float tempF = sensors.toFahrenheit(tempC);

  // Clear LCD before updating
  lcd.setCursor(0, 0); 

  if(tempC != DEVICE_DISCONNECTED_C) {
    // Print to Serial Monitor (for debugging)
    Serial.print("Temp: ");
    Serial.print(tempC);
    Serial.println("C");

    // Print to LCD Line 1
    lcd.print("Temp Celsius:");
    lcd.setCursor(0, 1); // Move to second line
    lcd.print(tempC);
    lcd.print((char)223); // Degree symbol
    lcd.print("C  ");
    lcd.print(tempF);
    lcd.print("F");
  } else {
    lcd.print("Sensor Error!");
    Serial.println("Error: Could not read temperature data");
  }

  delay(5000); 
}

```











```