

void setup () {
  pinMode (valvula, OUTPUT); 
}

void loop () {

 int sensorValue = analogRead (A0);

 if (sensorValue> 600) {
   digitalWrite (valvula, LOW);
   atraso (5000);
   digitalWrite (valvula, HIGH); 
 }

 outro{
   digitalWrite (valvula, HIGH);
   atraso (5000);
  }
  atraso (10000); 
}