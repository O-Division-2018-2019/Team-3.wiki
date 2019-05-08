# **Building phase**
DC motors are attached to arduino via connectors and the 2 2-channeled relays are also attached to arduino via male-male and male-female connectors.The drum is placed upon foam sheet of dimensions 15x15 cms base and 2 legs of 8x15 cms. The base and legs are connected through L-clamps.aluminium rod of length 35 cm is cut into 15cm and 20 cm length . the 20 cm length rod is fitted to the legs and 15 cm rod to cymbal.

# **Fabrication Phase**
The 2  2-channeled relays ,arduino,dc motors are closed inside a casing made up of foam sheet with hinge to it .all the wires and connectors are encloseed within it
# **program**
#define LIN1 9
#define LIN2 8
#define RIN1 6
#define RIN2 7 

void setup()
{
  Serial.begin (9600);
  pinMode(RIN1,OUTPUT); 
  pinMode(RIN2,OUTPUT);  
  pinMode(LIN1,OUTPUT); 
  pinMode(LIN2,OUTPUT); 
  pinMode(3,OUTPUT);
  pinMode(4,OUTPUT);
  digitalWrite(3,HIGH);
  digitalWrite(4,LOW);
} 
void loop() 
{ 
  int i;
  char x=Serial.read(); 
  if(x=='1')
  {
    
    for(i=0;i<16;i++)
    {
    digitalWrite(RIN1,HIGH); 
    digitalWrite(RIN2,LOW);
    delay(150); 
    digitalWrite(RIN1,LOW); 
    digitalWrite(RIN2,HIGH); 
    digitalWrite(LIN1,HIGH); 
    digitalWrite(LIN2,LOW);
    delay(150); 
    digitalWrite(RIN1,LOW); 
    digitalWrite(RIN2,LOW);
    digitalWrite(LIN1,LOW); 
    digitalWrite(LIN2,HIGH);
    delay(150);  
    digitalWrite(LIN1,HIGH); 
    digitalWrite(LIN2,LOW);
    delay(150);
    digitalWrite(LIN1,LOW); 
    digitalWrite(LIN2,HIGH);
    delay(150);
    digitalWrite(LIN1,LOW); 
    digitalWrite(LIN2,LOW);
    delay(150);
    }
    }
  if(x=='2')
  {
    
    digitalWrite(RIN1,LOW);
    digitalWrite(RIN2,LOW);
    digitalWrite(LIN1,LOW);
    digitalWrite(LIN2,LOW);
  
 }
 
 
}

# testing phase
|function|planned input for the function|test procedures for checking the function|expected output for the function|actual output after testing|pass\fail|
|-|-|-|-|-|-|
|1|commands to operate dc motors|give different inputs and check if the drumsticks attached to motor shaft rotates properly|proper working of motor shafts and beat produced|the shafts rotate properly and beats are produced efficiently|pass| 