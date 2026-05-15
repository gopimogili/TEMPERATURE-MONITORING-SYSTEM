# TEMPERATURE-MONITORING-SYSTEM
#include <DHT.h>

#define DHTPIN 4
#define DHTTYPE DHT22

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(9600);
  dht.begin();
}

void loop() {
  float temp = dht.readTemperature();
  float hum = dht.readHumidity();

  Serial.print("Temp: ");
  Serial.print(temp);
  Serial.print(" °C | ");

  Serial.print("Humidity: ");
  Serial.print(hum);
  Serial.println(" %");

  delay(2000);
}

#output
<img width="1905" height="916" alt="Image" src="https://github.com/user-attachments/assets/28f9d7c0-5831-4a8b-8ff9-6ebef6259520" />
