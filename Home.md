# Remote Controlled Bluetooth Music Player 

Team Members: Mekhala Bharadwaj, Prathamesh Khare, Prajna Mahadeva, Yash Vagal

## Table of Content
* [Project Idea](https://github.com/yashvagal/ece4180finalproject/wiki#project-idea)
* [Parts List](https://github.com/yashvagal/ece4180finalproject/wiki#parts-list)
* [Schematic and Connection Guide](https://github.com/yashvagal/ece4180finalproject/wiki#schematic-and-connection-guide)
* [Source Code](https://github.com/yashvagal/ece4180finalproject/wiki#source-code)
* [Presentation](https://github.com/yashvagal/ece4180finalproject/wiki/Home/_edit#presentation)
* [Demo](https://github.com/yashvagal/ece4180finalproject/wiki/Home/_edit#demo)
* [Future Direction](https://github.com/yashvagal/ece4180finalproject/wiki#future-direction)

## Project Idea
We came up with the idea for this gesture-controlled RC car with built-in speakers while brainstorming fun projects to demonstrate Bluetooth and hand gesture recognition capabilities. We wanted to build something that not only highlighted these cool technologies but also brought smiles during a stressful finals season. 

The concept originated when my roommate was playing music in our dorm and his phone rang, which paused the audio. He complained, "I wish I could change songs without ruining the vibe by pulling out my phone." That desire for more seamless music control sparked the idea - what if hand motions could become the interface? 

We then wanted a moving platform to house the speakers and bring interactivity beyond static hand waving. We have fond childhood memories of playing with remote-controlled cars, so combining long-range operation with an integrated gesture-DJing sound system seemed like the perfect blend of innovation and entertainment.

After trips to Micro Center and Best Buy to procure components, we set out to fabricate something novel yet retrospectively silly - a hand gesture robotic party on wheels, perhaps pointless but surely smiles-inducing. Seeing people's reactions following our zany contraption around campus while seamlessly cueing new songs through intuitive finger choreography made all those late nights of soldering and coding rewarding. This project taught us how blending disciplines can produce unexpectedly delightful solutions while sharing a spirit of fun.

![image](https://github.com/yashvagal/ece4180finalproject/assets/57601021/bb505367-f935-4910-9a70-5b8a5c4fd724)
![image](https://github.com/yashvagal/ece4180finalproject/assets/57601021/d9859b4b-4c53-4f3a-baa1-66b0833c0354)

## Parts List
* mbed Microcontroller (LPC1768) https://os.mbed.com/platforms/mbed-LPC1768/
* Class D Amplifier https://os.mbed.com/users/4180_1/notebook/tpa2005d1-class-d-audio-amp/
* Bluetooth Module https://os.mbed.com/users/4180_1/notebook/adafruit-bluefruit-le-uart-friend---bluetooth-low-/
* Speaker https://os.mbed.com/users/4180_1/notebook/using-a-speaker-for-audio-output/
* LCD Screen https://os.mbed.com/users/4180_1/notebook/ulcd-144-g2-128-by-128-color-lcd/
* uSD Card File System https://os.mbed.com/cookbook/SD-Card-File-System
### From Lab:
* 5V Power Supply (and adapter jack)
* Potentiometer
* H Bridge Motor
* Bluetooth Adafruit Deamplfier

## Schematic and Connection Guide
### Pin Diagram: 

![image](https://github.com/yashvagal/ece4180finalproject/assets/57601021/ae01ee29-8981-4cd8-9a1c-48675dd102ca)

### Schematic:

![image](https://github.com/yashvagal/ece4180finalproject/assets/57601021/0499836d-e8ee-4cf4-9c4e-dff46dc29b57)

## Source Code
All source code is included in this repository. Run it by importing the repository into the MBed Cloud Compiler. Make sure to included all the libraries.
```#include "mbed.h"
#include "rtos.h"
#include "wave_player.h"
#include "SDFileSystem.h"
#include "Motor.h"
//#include "RGBLed.h"
#include "string"
#include "uLCD_4DGL.h"

Motor motorA(p26, p21, p22); // pwm, fwd, rev
Motor motorB(p25, p24, p23); // pwm, fwd, rev

// Setup RGB led using PWM pins and class
//RGBLed myRGBled(p22,p23,p24); //red, green, blue PWM pins

// Setup to play wav file from SD Card
AnalogOut DACout(p18);
wave_player waver(&DACout);
SDFileSystem sd(p5, p6, p7, p8, "sd"); //SD card
uLCD_4DGL LCD(p9,p10,p11);
Mutex lcd_mutex;

// Setup for bluetooth
Serial blue(p28,p27);
BusOut myled(LED1,LED2,LED3,LED4);
DigitalOut led1(LED1);
DigitalOut led2(LED2);
DigitalOut led3(LED3);
DigitalOut led4(LED4);
volatile int songid=0;
volatile bool play=false;
string path;

//also setting any unused analog input pins to digital outputs reduces A/D noise a bit
//see http://mbed.org/users/chris/notebook/Getting-best-ADC-performance/
//DigitalOut P16(p16);
//DigitalOut P17(p17);
//DigitalOut P19(p19);
//DigitalOut P20(p20);
    char bnum = 0;
    char bhit = 0;
float motorSpeed = 0.0;
string song_title[4] = {"bsdop5", "gintamaop17", "drstoneop4", "narutoshippudenop19"};

void thread1(void const *args)
{
    // need to change code to use threads to play the wav file while avoiding disrupting continuous code flow
    // open wav file
    FILE *wave_file;
    while(1)
    {
        if(play==true)
    {
        led3 = !led3;
            path = "/sd/";
            path += song_title[songid];
            path += ".wav";
            wave_file=fopen(path.c_str(),"r");
            waver.play(wave_file);
            fclose(wave_file);
            play=false;
        Thread::wait(1000);

        }
    }
    
    
}

/*
void thread3(void const *args)
{
    int i;
    while(true) 
    {       // thread loop
        lcd_mutex.lock();
        LCD.locate(0,0);
        //LCD.set_font((unsigned char*) Small_6);
        LCD.printf("Thread2 count: %d",i);
        lcd_mutex.unlock();
        i++;
        Thread::wait(1000);
    }
}
*/
/*
void thread3(void const *args)
{
    // need to change code to use threads to play the wav file while avoiding disrupting continuous code flow
    // open wav file
    //FILE *wave_file;
    while(1)
    {
        int i=0;
        if((play==true)&&(i==0))
        {
            lcd_mutex.lock();
            LCD.locate(0,5);
            lcd_mutex.unlock();
            LCD.printf(song_title[songid].c_str());
            Thread::wait(10);
            i++;
        }
    }
}
*/



void thread2(void const *args)
{
    // need to change code to use threads to play the wav file while avoiding disrupting continuous code flow
    // open wav file
    while(1)
    {    
    motorA.speed(motorSpeed);
    motorB.speed(motorSpeed);
        if (blue.getc() == '!') 
        {
            if (blue.getc() == 'B') 
            { //button data packet
                bnum = blue.getc(); //button number
                bhit = blue.getc(); //1=hit, 0=release
                if (blue.getc() == char(~('!' + 'B' + bnum + bhit))) 
                { //checksum OK?
                   // myled = bnum - '1'; //current button number will appear on LEDs
                  led4 = !led4;

                    switch (bnum) 
                    {
                        case '1': //number button 1
                            if (bhit=='1') 
                            {
                                //add hit code here
                                songid = bnum -'1';
                                play=true;
                                LCD.printf(song_title[songid].c_str());
                                led1 = !led1;
    //                            LCD.printf(song_title[songid].c_str());

                                //motorSpeed += 0.2; // speed up
                                //myRGBled.write(0.0,1.0,0.0); //green
                            } 
                            else 
                            {
                                //add release code here
                            }
                            break;
                        case '2': //number button 2
                            if (bhit=='1') 
                            {
                            songid = bnum -'1';
                            play=true;
                            LCD.printf(song_title[songid].c_str());
                            led1 = !led1;
                            } 
                            break;
                        case '3': //number button 3
                            if (bhit=='1') 
                            {
                                songid = bnum -'1';
                                play=true;
                                LCD.printf(song_title[songid].c_str());
                                led1 = !led1;
    //add hit code here
                            } 
                            
                            break;
                        case '4': //number button 4
                            if (bhit=='1') 
                            {
                                songid = bnum -'1';
                                play=true;
                                LCD.printf(song_title[songid].c_str());
                                led1 = !led1;
                            }
                            
                            break;
                        case '5': //button 5 up arrow
                            if (bhit=='1') 
                            {
                                led2 = !led2;
                                //add hit code here
                                motorA.speed(1.0);
                                motorB.speed(1.0);
                                Thread::wait(100);
                                motorA.speed(0.0);
                                motorB.speed(0.0);
                                 // speed up
                                //myRGBled.write(0.0,1.0,1.0); // teal
                            } 
                            break;
                        case '6': //button 6 down arrow
                            if (bhit=='1') 
                            {
                                led2 = !led2;

                                motorA.speed(-1.0);
                                motorB.speed(-1.0);
                                Thread::wait(100);
                                motorA.speed(0.0);
                                motorB.speed(0.0);
                            } 
                            break;
                        case '7': //button 7 left arrow
                            if (bhit=='1') 
                            {
                                led2 = !led2;
                                //add hit code here
                                //myRGBled.write(0.3,0.0,0.6); // purple
                                motorA.speed(-1.0);
                                motorB.speed(1.0);
                                Thread::wait(100);
                                motorA.speed(0.0);
                                motorB.speed(0.0);
                            } 
                            
                            break;
                        case '8': //button 8 right arrow
                            if (bhit=='1') 
                            {
                                led2 = !led2;
                                motorA.speed(1.0);
                                motorB.speed(-1.0);
                                Thread::wait(100);
                                motorA.speed(0.0);
                                motorB.speed(0.0);
                            } 
                            
                            break;
                        default:
                            break;
                    }
                }
            }
     
        }   
    }
}

/*void thread3(void const *args)
{
    int i;
    while(true) 
    {       // thread loop
        //lcd_mutex.lock();
        LCD.locate(0,0);
        //LCD.set_font((unsigned char*) Small_6);
        LCD.printf("Thread2 count: %d",i);
        lcd_mutex.unlock();
        i++;
        Thread::wait(100);
    }
}
*/





int main()
{
  LCD.cls();

    LCD.text_height(1);
    LCD.text_width(1);
    LCD.color(WHITE);
    //LCD.printf("Temp Disp");
    


    
Thread t1(thread1);
Thread t2(thread2);


//Thread t3(thread3);

    while(1) 
    {
        Thread::wait(50);
    }

}
```

## Presentation 
https://docs.google.com/presentation/d/14Aay_Fqr1pk54rqnAp4EX-MZI0SboOUG/edit?usp=drive_link&ouid=106053039595167141386&rtpof=true&sd=true

## Demo

https://github.com/yashvagal/ece4180finalproject/assets/57601021/45d645c2-85d3-4d38-8a57-a2d2a0d47ca1

https://github.com/yashvagal/ece4180finalproject/assets/57601021/a0aebab4-dd77-48fe-829f-4a9978ef9a3c


## Future Direction
In conclusion, developing this gesture-controlled Bluetooth speaker RC car was an incredibly fun and rewarding way to demonstrate long-range wireless communication and hand gesture recognition with a creative twist. It challenged us to move past conventional applications like home automation into more playful integrations tailored to spark joy.

The enthusiastic response from the crowds drawn by its novelty highlights untapped potential enriching experiences by blending leading edge technology with human-centric design. We believe the future possibilities emerging from these interfacing approaches are vast, whether applied to accessibility needs, next-gen interfaces, or imaginative entertainment mediums.

Moving forward, we aim to enhance the versatility of the gesture controls using machine learning for custom personalization. We also hope to refine the industrial design and add interactive lighting elements toward a festival-ready scale variant. On the software side, capabilities like gesture-triggered video capture would enable augmented memories.  

While originally an amusing demonstration project, the rewarding user responses and multiplier creative possibilities have motivated us to continue iterating. We are excited to determine additional ways to design unexpected moments of delight by fusing engineering disciplines with playful innovation. This experience has reinforced our conviction in leveraging technology channels not just for practical applications but also emotional connections.