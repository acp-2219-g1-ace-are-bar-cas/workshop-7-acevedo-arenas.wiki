# Workshop 7

## Setup

For this workshop we have setup two Arduino UNO microcontrollers in a master-slave configuration through I2C communication. In summary, what we are trying to accomplish is to use the slave microcontroller to send temperature data from a sensor to the master device using the I2C protocol, that master device then activates a(n) LED only when the received temperature is above 30°C.

Following is an image of how we wired the physical elements:
![image](https://user-images.githubusercontent.com/34014592/169132265-20eeb4d5-8874-4b2b-ab41-371f790a4a38.png)

## Activity Diagram

Here we show an overview of what is happening between the two microcontrollers. We chose to implement one-directional communication via the Controller Writer pattern [[1]](https://docs.arduino.cc/learn/communication/wire) in which we update a global temperature variable in the slave device which is checked in the loop() to decide whether to turn the LED on or off:
![Sequence diagram](https://user-images.githubusercontent.com/34014592/169160759-4bac9f86-6ddd-486a-a1fd-e1eb16007351.png)


## Code Documentation

We explain the code with comments within it.

### Master code:
```
#include <Wire.h>

int I2C_PIN = 9;

void setup()
{
    // setup for I2C at pin 9
    Wire.begin(I2C_PIN);
}

void loop()
{
    // read current temperature and save it to a 32 bit float
    float currTemp = analogRead(A0);

    if (currTemp > 0)
    {
        // write temperature reading to I2C bus
        Wire.beginTransmission(I2C_PIN);
        Wire.write(currTemp);
        Wire.endTransmission();
    }
}
```

### Slave Code:
```
#include <Wire.h>

float temperature = 1.0;
int I2C_PIN = 9;

void setup()
{
  // set up I2C at pin 9 and sets the method that should be invoked when
  // a received event occurs
  Wire.begin(I2C_PIN);
  Wire.onReceive(receiveEvent);

  // use pin 2 as OUTPUT (for LED)
  pinMode(2, OUTPUT);
}

void receiveEvent(int bytes)
{
  // read 1 byte from the I2C bus and assign to global temperature
  temperature = Wire.read();
}

void loop()
{
  // turn on the LED if temperature >= 30, otherwise turn it off
  if (temperature >= 30)
  {
    digitalWrite(2, HIGH);
  }
  else
  {
    digitalWrite(2, LOW);
  }
  delay(1000);
}
```

## Testing & Video
Link: [https://www.youtube.com/watch?v=bQWh_CA7NYo&feature=youtu.be](https://www.youtube.com/watch?v=bQWh_CA7NYo&feature=youtu.be)

Members:
- Jose Acevedo
- Cristian Arenas
