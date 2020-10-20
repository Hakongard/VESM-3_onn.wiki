###  3.1
* Raspberry pi hefur stýrikerfi en ekki Arduino.
* Raspberry pi hefur microprocessor en Arduino microcontroller.
* Það er gott að tengja arduino og raspberry pi því arduino er mjög gott að taka input frá skynjurum og öðru. 
þá gæti það sent þær upplýsingar á rasspberry pi og það sent á netið.


### 3.2
[Kóðinn fyrir arduino](https://github.com/Hakongard/VESM-3_onn/blob/master/Skj%C3%A1mynd%202020-10-20%20091727.png)


`import serial
import RPi.GPIO as GPIO
import time

ser=serial.Serial("/dev/ttyACM0",9600)  #change ACM number as found from ls /dev/tty/ACM*
ser.baudrate=9600
def blink(pin):


    GPIO.output(pin,GPIO.HIGH)  
    time.sleep(1)  
    GPIO.output(pin,GPIO.LOW)  
    time.sleep(1)  
    return

GPIO.setmode(GPIO.BOARD)
GPIO.setup(11, GPIO.OUT)
while True:

  read_ser=ser.readline()
  msg = read_ser.decode('utf-8') # To convert byte strings to Unicode, líka hægt að nota bytes.decode(read_ser)
  print(msg) 
  if(msg.strip()=="Wassa"):
      blink(11)`
