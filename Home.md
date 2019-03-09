Welcome to https://www.tinkercad.com/

[tx.ino]
void setup(){
  Serial.begin(115200);
}
 
void loop(){
  Serial.print("1");   // LED on
  delay(500);
  Serial.print("0");   // LED off
  delay(500);
}

[rx.ino]
void setup(){
  Serial.begin(115200);
  pinMode(13, OUTPUT);
}
 
void loop(){
  if(Serial.available()){
   char c = Serial.read();
    if(c == '1') {
      digitalWrite(13, HIGH);
    } else {
      digitalWrite(13, LOW);
    }
  }  
}

***
