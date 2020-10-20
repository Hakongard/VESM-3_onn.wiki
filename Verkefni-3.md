###  3.1
* Raspberry pi hefur stýrikerfi en ekki Arduino.
* Raspberry pi hefur microprocessor en Arduino microcontroller.
* Það er gott að tengja arduino og raspberry pi því arduino er mjög gott að taka input frá skynjurum og öðru. 
þá gæti það sent þær upplýsingar á rasspberry pi og það sent á netið.



### 3.2

Kóðin fyrir arduino 


`String data="Wassa";

void setup() {
// put your setup code here, to run once:
  Serial.begin(9600);

}

void loop() {
  // put your main code here, to run repeatedly:
  Serial.println(data);//data that is being Sent
  delay(200);
}`