**Sub-System : Dispensing Unit**

**Fabrication Plan**

A servo motor of mg995 is used here.Foam board 0f 4mm is cut into the required dimensions using cutter.Cups are placed according the angles.

**Interaction Aspect**

servo motor is attached using screws and the dispensing part is adjusted according to its angle.

**Programme**

#include<Servo.h>
Servo myservo;
int pos=0;

void setup()
{
myservo.attach(7);
}

void loop()
{
  for(pos=0;pos<=180;pos+=1)
  {
    myservo.write(pos);
    delay(15);
  }
  for(pos=180;pos=0;pos=1)
  {
    myservo.write(pos);
    delay(15);
}
}