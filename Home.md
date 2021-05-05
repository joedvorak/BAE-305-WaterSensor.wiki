Welcome to the BAE-305-WaterSensor wiki!

```c
#include <LiquidCrystal.h>
LiquidCrystal lcd(13,12,11,10,9,8);     //Connect the LCD to pins 8-13

int pH=A1;
int turbidity=A0;                       //Set the variables for pH and turbidity

int RedPin=6;                           //Hook LED to 3,5,6 flat edge on 6
int GreenPin=5;
int BluePin=3;

#define SensorPin 1         //pH meter Analog output to Arduino Analog Input 0
unsigned long int avgValue;  //Store the average value of the sensor feedback
float b;
int buf[10],temp;





void setup() {  
              
  lcd.begin(16,2);
  lcd.clear();

  pinMode(RedPin, OUTPUT);
  pinMode(GreenPin, OUTPUT);
  pinMode(BluePin, OUTPUT);
  pinMode(7,OUTPUT);
 pinMode(13,OUTPUT);  
  Serial.begin(9600);  
  Serial.println("Ready");    //Test the serial monitor
}

void loop()
{
  for(int i=0;i<10;i++)       //Get 10 sample value from the sensor for smooth the value
  { 
    buf[i]=analogRead(SensorPin);
    delay(10);
  }
  for(int i=0;i<9;i++)        //sort the analog from small to large
  {
    for(int j=i+1;j<10;j++)
    {
      if(buf[i]>buf[j])
      {
        temp=buf[i];
        buf[i]=buf[j];
        buf[j]=temp;
      }
    }
  }
```
