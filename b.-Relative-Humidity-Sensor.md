RH sensor code

``` cpp
//Relative Humidity code

#include "DHT.h"

#define DHTPIN 7        // Changed from 2 to 7 for your setup
#define DHTTYPE DHT22   // The SEN0137 uses DHT22 logic

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(9600);
  Serial.println(F("SEN0137 Sensor Test (Pin 7)"));
  dht.begin();
}

void loop() {
  delay(5000); // Wait 5 seconds between readings

  float h = dht.readHumidity();
  float t = dht.readTemperature();        // Celsius
  float f = dht.readTemperature(true);    // Fahrenheit

  if (isnan(h) || isnan(t)) {
    Serial.println(F("Error: Check your wiring on Pin 7!"));
    return;
  }

  Serial.print(F("Humidity: "));
  Serial.print(h);
  Serial.print(F("%  Temp: "));
  Serial.print(t);
  Serial.print(F("°C / "));
  Serial.print(f);
  Serial.println(F("°F"));
}


```