**Subsystem : Sorting Unit**

**Fabrication Plan**

Acrylic sheet of 5mm was taken. Through the process of laser cutting it is cut into circular(disc) like shapes.There two circular dics. The discs are used to sort the gems further.Here the color sensor(RGB) is used to detect the colour of the gem.the upper disc rotates while lower disc is not moving . the upper disc carries the marble to the detection area under the RGB sensor . 

**Interaction Aspect** 
The two circular discs are connected using  the M3 nuts of 2mm. Then the color sensor(RGB) is used to detect the colour of the gem which is fit into the foam board using its dimension. 

**Program**
|#include<Servo.h>
Servo s1,s2;
#define S0 4
#define S1 5
#define S2 6
#define S3 7
#define sensorOut 8
int frequency = 0;
int r,g,b;
void setup() {
  pinMode(S0, OUTPUT);
  pinMode(S1, OUTPUT);
  pinMode(S2, OUTPUT);
  pinMode(S3, OUTPUT);
  pinMode(sensorOut, INPUT);
 
  
  // Setting frequency-scaling to 20%
  digitalWrite(S0,HIGH);
  s1.attach(10);
  s2.attach(11);
  Serial.begin(9600);
  s1.write(0);
}
void loop() {
  // Setting red filtered photodiodes to be read
    s1.write(160);
    delay(2000);
    s1.write(55);
  delay(2000);
 
  digitalWrite(S2,LOW);
  digitalWrite(S3,LOW);
  // Reading the output frequency
  r = pulseIn(sensorOut, LOW);
 
  // Printing the value on the serial monitor
  Serial.print("R= ");//printing name
  Serial.print(frequency);//printing RED color frequency
  Serial.print("  ");
  delay(100);
  
  // Setting Green filtered photodiodes to be read
  digitalWrite(S2,HIGH);
  digitalWrite(S3,HIGH);
  // Reading the output frequency
  g = pulseIn(sensorOut, LOW);

  // Printing the value on the serial monitor
  Serial.print("G= ");//printing name
  Serial.print(frequency);//printing RED color frequency
  Serial.print("  ");
  delay(100);
  // Setting Blue filtered photodiodes to be read
  digitalWrite(S2,LOW);
  digitalWrite(S3,HIGH);
  // Reading the output frequency
  b = pulseIn(sensorOut, LOW);
  
  // Printing the value on the serial monitor
  Serial.print("B= ");//printing name
  Serial.print(frequency);//printing RED color frequency
  Serial.println("  ");
  delay(100);
  delay(3000);
     if(b>=74 && b<=81 )
  {
        Serial.println("hello blue");
    s2.write(0);
       digitalWrite(10,HIGH);
       s1.write(0);
       delay(2000);
  }

else if(r<=100 && r>=91 )
  {
    Serial.println("hello red");
    s2.write(35);
    digitalWrite(9,HIGH);
      s1.write(0);
       delay(2000);
  }
   else 
  {
       
        Serial.println("hello blue");
         s2.write(65);
       digitalWrite(11,HIGH);
       s1.write(0);
       delay(2000);
  }
 
  }


**Picture of sub system**


![WhatsApp Image 2019-05-06 at 01 32 35](https://user-images.githubusercontent.com/46922909/57199945-bb57f680-6fa2-11e9-84cb-a69097d13470.jpeg)


![WhatsApp Image 2019-05-06 at 01 31 17](https://user-images.githubusercontent.com/46922909/57199946-bb57f680-6fa2-11e9-97c7-89f496bbb5c2.jpeg)
