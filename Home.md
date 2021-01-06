# Line Detecting MCU Motorized Vehicle
## An Embedded Systems project with an Extreme Learning Curve

# Table of Content

1. [Scope](#scope)
2. [Abbreviations](#abbreviations)
3. [Overview](#overview)
    1. [Power System](#powersystem31)
    2. [Motors](#motors32)
    3. [User Interface](#userinterface33)
    4. [IR Emitter and Detector](#irdetector34)
    5. [Serial Communication Pins](#scp35)
    6. [IOT Module](#iotmodule36) 
4. [Hardware](#hardware)
    1. [Power System](#powersystem41)
    2. [Motors](#motors42)
    3. [User Interface](#userinterface43)
        - [LCD](#lcd43)
    4. [IR Emitter and Decetcor](#irdetector44)
    5. [Serial Communication Pins](#scp45)
    6. [IOT Module](#iotmodule46)
5. [Power Analysis](#poweranalysis)
6. [Test Process](#testprocess)
    1. [Power System](#powersystem51)
        - [Battery Supply Power Fix](#batterysupply61)
    2. [LCD Display/Switches](#lcddisplay62)
    3. [Motor Control](#motorcontrol63)
    4. [Shape Code](#shapecode64)
    5. [Line Detection](#linedetection65)
    6. [Transmittin and Receiving a Command](#command66)
    7. [Movement Using IOT Commands](#iotcommand67)
    8. [Wireless and Self-Guided Navigation](#navigation68)  
7. [Software](#software)
    1. [main](#main71)
    2. [Initialization](#init72)
    3. [Interrupts](#interrupt73)
    4. [IOT](#iot74)
    5. [Transimt Signal](#tsignal75)
    6. [Line Detection Course Execution](#lineexecution76)
8. [Flowchart](#flowchart)
    1. [Main](#main81)
    2. [Initialization](#initialization82)
        - [Timer Initialization](#timerinit82)
        - [Port Initialization](#portinit82)
        - [Serial Initialization](#serialinit82)
    3. [Interrupts](#interrupts83)
    4. [IOT](#flowiot84)
        - [IOT Configuration](#iotconf84)
        - [IOT Command Type](#iotct84)
        - [IOT Command Interval](#iotci84)
    5. [Transmit Signal](#transmitsignal85)
    6. [Line Detection Course Execution](#linecourse86)
9. [Software Listing](#softwarelisting)
    1. [Main](#main91)
    2. [Initialization](#init92)
        - [Ports.c](#portsc92)
        - [Timers.c](#timersc92)
        - [Serial.c](#serialc92)
    3. [Interrupts](#interrupts93)
        - [Timer Interrupt](#timerint93)
        - [ADC Interrupt](#adcint93)
        - [Switch Interrupt](#swint93)  
        - [Serial Interrupt](#srint93)
    4. [IOT](#iot94)
        - [IOT Configuration](#iotconfig94)
        - [Read IOT Command](#iotcommand94)
        - [Read IOT Interval](#iotinterval94)
    5. [Transmit Signal](#transmitsignal95)
    6. [Line Detection Course Execution](#lineexecution96)    
10. [Conclusion](#conclusion)



## 1. Scope <a name="scope"></a>

## 2. Abbreviations <a name="abbreviations"></a>

## 3. Overview <a name="overview"></a>
###    1. Power System <a name="powersystem31"></a>
###    2. Motors <a name="motors32"></a>
###    3. User Interface <a name="userinterface33"></a>
###    4. IR Emitter and Detector <a name="irdetector34"></a>
###    5. Serial Communication Pins <a name="scp35"></a>
###    6. IOT Module <a name="iotmodule36"></a>

## 4. Hardware <a name="hardware"></a>
###    1. Power System <a name="powersystem41"></a>
###    2. Motors <a name="motors42"></a>
###    3. User Interface <a name="userinterface43"></a>
###        - LCD <a name="lcd43"></a>
###    4. IR Emitter and Decetcor <a name="irdetector44"></a>
###    5. Serial Communication Pins <a name="scp45"></a>
###    6. IOT Module <a name="iotmodule46"></a>

## 5. Power Analysis <a name="poweranalysis"></a>

## 6. Test Process <a name="testprocess"></a>
###    1. Power System <a name="powersystem51"></a>
###        - Battery Supply Power Fix <a name="batterysupply61"></a>
###    2. LCD Display/Switches <a name="lcddisplay62"></a>
###    3. Motor Control <a name="motorcontrol63"></a>
###    4. Shape Code <a name="shapecode64"></a>
###    5. Line Detection <a name="linedetection65"></a>
###    6. Transmittin and Receiving a Command <a name="command66"></a>
###    7. Movement Using IOT Commands <a name="iotcommand67"></a>
###    8. Wireless and Self-Guided Navigation <a name="navigation68"></a>  

## 7. Software <a name="software"></a>
###    1. Main <a name="main71"></a>
###    2. Initialization <a name="init72"></a>
###    3. Interrupts <a name="interrupt73"></a>
###    4. IOT <a name="iot74"></a>
###    5. Transimt Signal <a name="tsignal75"></a>
###    6. Line Detection Course Execution <a name="lineexecution76"></a>

## 8. Flowchart <a name="flowchart"></a>
###    1. Main <a name="main81"></a>
###    2. Initialization <a name="initialization82"></a>
###        - Timer Initialization <a name="timerinit82"></a>
###        - Port Initialization <a name="portinit82"></a>
###        - Serial Initialization <a name="serialinit82"></a>
###    3. Interrupts <a name="interrupts83"></a>
###    4. IOT <a name="flowiot84"></a>
###        - IOT Configuration <a name="iotconf84"></a>
###        - IOT Command Type <a name="iotct84"></a>
###        - IOT Command Interval <a name="iotci84"></a>
###    5. Transmit Signal <a name="transmitsignal85"></a>
###    6. Line Detection Course Execution <a name="linecourse86"></a>

## 9. Software Listing <a name="softwarelisting"></a>
###    1. Main <a name="main91"></a>
###    2. Initialization <a name="init92"></a>
###        - Ports.c <a name="portsc92"></a>
###        - Timers.c <a name="timersc92"></a>
###        - Serial.c <a name="serialc92"></a>
###    3. Interrupts <a name="interrupts93"></a>
###        - Timer Interrupt <a name="timerint93"></a>
###        - ADC Interrupt <a name="adcint93"></a>
###        - Switch Interrupt <a name="swint93"></a>
###        - Serial Interrupt <a name="srint93"></a>
###    4. IOT <a name="iot94"></a>
###        - IOT Configuration <a name="iotconfig94"></a>
###        - Read IOT Command <a name="iotcommand94"></a>
###        - Read IOT Interval <a name="iotinterval94"></a>
###    5. Transmit Signal <a name="transmitsignal95"></a>
###    6. Line Detection Course Execution <a name="lineexecution96"></a>  

## 10. Conclusion <a name="conclusion"></a>