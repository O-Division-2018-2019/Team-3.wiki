# **Building Phase**
  Foam sheet is cut into 30x15cm dimensions.we have taken 10 mm foam sheet.the wood is cut into 60x60 cm for base of our machine and for the shelf we have used 15*15 cm dimension of wood.the dc motors are fitted into the foam sheets adjacent to each other.the drumsticks are attached to dc motor with washers and servo gripper for stability of drumsticks.A led is fitted into the foam sheet .LED is connected to arduino via connectors


# **fabrication phase**
 The drumsticks are cut to appropriate length.the base is coated with paint.the dc motors are enclosed in the case.the wooden shelf is used for proper structure of machine.the arduino is placed inside the casing and the connectors too.

# program(led indication)
void loop
{

pinMode(3,OUTPUT);

pinMode(4,OUTPUT);
}


void setup
{

digitalWrite(3,HIGH);

digitalWrite(4,LOW);
}

# testing phase
|function|planned inputs for the function|test procedure for checking function|expected output for the function|actual output after testing|pass\fail|
|-|-|-|-|-|-|
|1|code to perform light indication|give the input so that light glows|a light glows when bot turned on|a light glows when bot turned on|pass|
