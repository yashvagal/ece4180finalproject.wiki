# Remote Controlled Bluetooth Music Player 

Team Members: Mekhala Bharadwaj, Prathamesh Khare, Prajna, Yash Vagal

Look at our video presentation and demo:

Presentation: 

Demonstration:

# Table of Content
* [Project Idea](https://github.com/yashvagal/ece4180finalproject/wiki#project-idea)
* [Parts List](https://github.com/yashvagal/ece4180finalproject/wiki#parts-list)
* [Schematic and Connection Guide](https://github.com/yashvagal/ece4180finalproject/wiki#schematic-and-connection-guide)
* [Source Code](https://github.com/yashvagal/ece4180finalproject/wiki#source-code)
* [Future Direction](https://github.com/yashvagal/ece4180finalproject/wiki#future-direction)

# Project Idea
We came up with the idea for this gesture-controlled RC car with built-in speakers while brainstorming fun projects to demonstrate Bluetooth and hand gesture recognition capabilities. We wanted to build something that not only highlighted these cool technologies but also brought smiles during a stressful finals season. 

The concept originated when my roommate was playing music in our dorm and his phone rang, which paused the audio. He complained, "I wish I could change songs without ruining the vibe by pulling out my phone." That desire for more seamless music control sparked the idea - what if hand motions could become the interface? 

We then wanted a moving platform to house the speakers and bring interactivity beyond static hand waving. We have fond childhood memories of playing with remote-controlled cars, so combining long-range operation with an integrated gesture-DJing sound system seemed like the perfect blend of innovation and entertainment.

After trips to Micro Center and Best Buy to procure components, we set out to fabricate something novel yet retrospectively silly - a hand gesture robotic party on wheels, perhaps pointless but surely smiles-inducing. Seeing people's reactions following our zany contraption around campus while seamlessly cueing new songs through intuitive finger choreography made all those late nights of soldering and coding rewarding. This project taught us how blending disciplines can produce unexpectedly delightful solutions while sharing a spirit of fun.
# Parts List
* mbed Microcontroller (LPC1768) https://os.mbed.com/platforms/mbed-LPC1768/
* Class D Amplifier https://os.mbed.com/users/4180_1/notebook/tpa2005d1-class-d-audio-amp/
* Bluetooth Module https://os.mbed.com/users/4180_1/notebook/adafruit-bluefruit-le-uart-friend---bluetooth-low-/
* Speaker https://os.mbed.com/users/4180_1/notebook/using-a-speaker-for-audio-output/
* LCD Screen https://os.mbed.com/users/4180_1/notebook/ulcd-144-g2-128-by-128-color-lcd/
* uSD Card File System https://os.mbed.com/cookbook/SD-Card-File-System
### From Lab
* 5V Power Supply (and adapter jack)
* Potentiometer
* H Bridge Motor
* Bluetooth Adafruit Deamplfier

# Schematic and Connection Guide
### Pin Diagram: 

![image](https://github.com/yashvagal/ece4180finalproject/assets/57601021/8b6d651d-6541-49c0-994f-edf554572084)

### Schematic:

![image](https://github.com/yashvagal/ece4180finalproject/assets/57601021/0499836d-e8ee-4cf4-9c4e-dff46dc29b57)

# Source Code:
All source code is included in this repository. Run it by importing the repository into the MBed Cloud Compiler. Make sure to included all the libraries.
```#include "mbed.h"
#include "rtos.h"
#include "SDFileSystem.h"
#include "wave_player.h"
#include "uLCD_4DGL.h"
#include "stdio.h"

SDFileSystem sd(p5, p6, p7, p8, "sd"); // SD card

AnalogOut DACout(p18);
AnalogIn potentiometer(p20);  // Connect potentiometer to this pin

wave_player waver(&DACout);
uLCD_4DGL LCD(p9, p10, p11);
Mutex lcd_mutex;
PwmOut RGBLED_r(p23);
PwmOut RGBLED_g(p24);
PwmOut RGBLED_b(p25);

BusOut myled(LED1, LED2, LED3, LED4);
Serial blue(p28, p27);

RawSerial pc(USBTX, USBRX);
RawSerial dev(p28, p27);
DigitalOut led1(LED1);
DigitalOut led4(LED4);

float getVolume() {
    // Read the potentiometer value and map it to a volume range (0.0 to 1.0)
    float volume = potentiometer.read();

    // Invert the volume control for clockwise rotation
    volume = 1.0 - volume;

    // Adjust the scaling here (example: map the potentiometer range to 0.2 to 1.0)
    volume = 0.2 + volume * 0.8;

    return volume;
}

void dev_recv() {
    char command = dev.getc();
    switch (command) {
        case 'S':  // Start playing
            startPlaying();
            break;
        case 'P':  // Pause or stop playing
            pausePlaying();
            break;
        case 'V':  // Adjust volume
            adjustVolume();
            break;
        case '1':  // Play Song 1
            playSong("/sd/song1.wav");
            break;
        case '2':  // Play Song 2
            playSong("/sd/song2.wav");
            break;
        // Add more cases for additional songs
        default:
            break;
    }
}

void pc_recv() {
    char command = pc.getc();
    switch (command) {
        case 'S':  // Start playing
            startPlaying();
            break;
        case 'P':  // Pause or stop playing
            pausePlaying();
            break;
        case 'V':  // Adjust volume
            adjustVolume();
            break;
        case '1':  // Play Song 1
            playSong("/sd/song1.wav");
            break;
        case '2':  // Play Song 2
            playSong("/sd/song2.wav");
            break;
        // Add more cases for additional songs
        default:
            break;
    }
}

void startPlaying() {
    FILE *wave_file = fopen("/sd/current_song.wav", "r");
    if (wave_file != NULL) {
        waver.setVolume(getVolume());
        waver.play(wave_file);
        fclose(wave_file);
    }
}

void pausePlaying() {
    waver.stop();
}

void adjustVolume() {
    waver.setVolume(getVolume());
}

void playSong(const char* songPath) {
    FILE *wave_file = fopen(songPath, "r");
    if (wave_file != NULL) {
        fclose(wave_file);
        const char* currentSongPath = "/sd/current_song.wav";
        remove(currentSongPath);
        if (rename(songPath, currentSongPath) == 0) {
            printf("Current song set to %s\n", songPath);
        } else {
            printf("Error setting current song\n");
        }
    }
}

int main() {
    LCD.cls();

    Thread t1(thread1);
    Thread t2(thread2);
    Thread t3(thread3);
    Thread t4(thread4);

    pc.baud(9600);
    dev.baud(9600);

    pc.attach(&pc_recv, Serial::RxIrq);
    dev.attach(&dev_recv, Serial::RxIrq);

    while (true) {
        Thread::wait(500);
    }
}
```

# Future Direction
In conclusion, developing this gesture-controlled Bluetooth speaker RC car was an incredibly fun and rewarding way to demonstrate long-range wireless communication and hand gesture recognition with a creative twist. It challenged us to move past conventional applications like home automation into more playful integrations tailored to spark joy.

The enthusiastic response from the crowds drawn by its novelty highlights untapped potential enriching experiences by blending leading edge technology with human-centric design. We believe the future possibilities emerging from these interfacing approaches are vast, whether applied to accessibility needs, next-gen interfaces, or imaginative entertainment mediums.

Moving forward, we aim to enhance the versatility of the gesture controls using machine learning for custom personalization. We also hope to refine the industrial design and add interactive lighting elements toward a festival-ready scale variant. On the software side, capabilities like gesture-triggered video capture would enable augmented memories.  

While originally an amusing demonstration project, the rewarding user responses and multiplier creative possibilities have motivated us to continue iterating. We are excited to determine additional ways to design unexpected moments of delight by fusing engineering disciplines with playful innovation. This experience has reinforced our conviction in leveraging technology channels not just for practical applications but also emotional connections.