# Micro Controller for Mine
![(Block)](http://i66.tinypic.com/2ch6p1l.jpg)        
    
Of the units considered, three potential devices were selected as good potential candidates. In
order of preference they are:
• PIC18F26K22
• dsPIC33EV256GM102
• PIC18F23K22
The first and third options are both 8-bit architectures and the dsPIC33EV256GM102 is 16-bit.
All provide fairly similar support in terms of I/O and peripheral connectivity. The 18F26K22
provides all the necessary serial connections and holds a significant advantage over the
18F23K22 as it possesses addition timers and more advanced I/O capabilities.
One may wonder why the 16-bit dsPIC33EV256GM102 was not placed at the top of this list.
Simply put, the unit seems excessive for this particular application. It is capable of performing
significantly more MIPS than 18F23K22, but at both an increased power consumption and heat
output.
The 18F23K22 represents the absolute bare minimum device that still satisfies the most
important requirements; namely peripheral connections and operating voltage. However it lacks
in both number of available timers and program memory

# Micro Controller for Remote
![(Block)](http://i67.tinypic.com/rjjt00.jpg)               
The selection criteria for the remote were very similar, with a greater emphasis placed on low
power consumption. Of the units examined, the following were chosen as possible candidates.
• PIC16F1579
• PIC18F26K22
The PIC16F1579 has a lower power requirement, provides the necessary peripheral interfaces
and has adequate programable memory. The fallback for this unit is the 18F26K22 as it is
identical to the unit used in the mine and more than meets the requirements.

# Buttons
The buttons for the remote were selected so as to be both informative and aesthetically
pleasing.             
![(Block)](http://i65.tinypic.com/onxhg.jpg)