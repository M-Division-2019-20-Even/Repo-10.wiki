# CODE:
---
void setup() 

{

 Serial.begin(9600);

 pinMode(13,OUTPUT);

 pinMode(14,OUTPUT);

 pinMode(15,OUTPUT);

 pinMode(16,OUTPUT);

 pinMode(17,OUTPUT);

 pinMode(18,OUTPUT);

 pinMode(20,INPUT);

 pinMode(21,INPUT);

 pinMode(11,INPUT);
 
 

}

void loop() 

{

 int IR_sensor=digitalRead(20);

 char c = digitalRead(21);

 char d = digitalRead(11);

 if(c==HIGH)

 {

    digitalWrite(13,HIGH);// screw feeder

    digitalWrite(14,LOW);

    if(IR_sensor==1)

    {
      digitalWrite(15,HIGH);  // blade

      digitalWrite(16,LOW);
    
    }

  }
  

  if(d==HIGH)

  {
    digitalWrite(17,HIGH);  // sugar coating

    digitalWrite(18,LOW);

  }

  
}