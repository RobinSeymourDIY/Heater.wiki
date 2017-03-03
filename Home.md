                  ARDUINO CODE


*********RELAY CONTROLLED HEATER CODE***********
// First we include the libraries
#include <OneWire.h> 
#include <DallasTemperature.h>
/********************************************************************/
// Data wire is plugged into pin 2 on the Arduino 
#define ONE_WIRE_BUS 2 
int pinOut = 8;  // initializing pinOut as integer
/********************************************************************/
// Setup a oneWire instance to communicate with any OneWire devices  
// (not just Maxim/Dallas temperature ICs) 
OneWire oneWire(ONE_WIRE_BUS); 

/********************************************************************/
// Pass our oneWire reference to Dallas Temperature. 
DallasTemperature sensors(&oneWire);
//initializing actual temperature as ActualTemp
double ActualTemp; 

/********************************************************************/ 
void setup() 
{ 
 // start serial port 
 Serial.begin(9600); 
 Serial.println("Dallas Temperature IC Control Library Starting Up"); 
 sensors.begin(); 
} 

void loop()
{ 
 // call sensors.requestTemperatures() to issue a global temperature 
 // request to all devices on the bus 

/********************************************************************/
 Serial.print(" Requesting temperatures..."); 
 sensors.requestTemperatures(); // Send the command to get temperature readings 
 //Serial.println("DONE"); 

/********************************************************************/
 //Setting ActualTemp to output of sensors function
 ActualTemp = sensors.getTempCByIndex(0); 
 Serial.print("Temperature is: "); 
 Serial.print(ActualTemp); 

 //Setting the 8th pin on the arduino board to output
 pinMode(8, OUTPUT);

 //if actual temperature is less than 50 degrees celcius
 if (ActualTemp < 50){
    digitalWrite(pinOut, HIGH); //Turn on the relay (signal pin connected to pin 8)
    Serial.print("Relay On");
  }
 else {
   Serial.print("Relay Off"); //Turn off the relay (signal pin connected to pin 8)
   digitalWrite(pinOut, LOW);
  }
   delay(500); // delay by 0.5 seconds           
}

  



   


