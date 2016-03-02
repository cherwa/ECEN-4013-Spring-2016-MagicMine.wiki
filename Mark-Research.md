# Mine Battery
![(Block)](http://i67.tinypic.com/1676m13.jpg)              
For specific mine batteries five batteries were compared: two TENERGY batteries, two ULTRALIFE batteries, and a Kingmaker. The Kingmaker was quickly eliminated due to its lack of a protection circuit. Based on power requirements from the team, we should be able to use the smaller two batteries of the TENERGY and ULTRALIFE series, eliminating options with over 3AH of power (4). After reviewing both the TENERGY and ULTRALIFE batteries, that they are similar enough in composition that I cannot justify the 200% increase for the ULTRALIFE. Therefore, the 7.4V 2.2AH TENERGY battery is my first choice.  However, upon further comparison against a 3.7V version, I have included this battery as my second option at 3.7V

# Remote Battery
![(Block)](http://i63.tinypic.com/2qwq2iv.jpg)               
For specific remote batteries, I compared 3 different batteries. The main unit of measurement among these batteries was mAH. Based on the information from my group, I calculated that our remote would need around 300mAH/H, which would mean a 600mAH battery should suffice. Adding a safety factor of 50% gives us around 900mAH which is closest to PRT-00339. The 600mAH option might work but should be saved for backup.

# Charger Transmitter
![(Block)](http://i64.tinypic.com/ibf3sy.jpg)          
For our inductive charging transmission circuit, I compared three different types inductive coils in different housings and types. Two of the options were QI standard and the third was simply a set of metal coils. Two of the options were components while another of the options was pre build completely. Upon comparing the efficiency and power output of the QI chargers against the non-QI chargers, I have determined that we will want a QI charger (1). This eliminates the Inductive Charge Set. Comparing the 50% efficiency charge range between the pre-built and the component, it would seem the component would have a 25% larger charge range. Due to this, I would recommend the Universal Qi Wireless. 

# Charger Receiver
![(Block)](http://i68.tinypic.com/1zps785.jpg)            
For our inductive charging receiver circuit, I compared three different inductive reception coils. Each model has a regulating board that holds the voltage and current to a near constant. Two of the devices use wire termination while one uses Micro USB termination. Upon comparing the three, the USB receiver has the highest current rates, as well as being the most simple to connect to the charging circuit (2). Therefore, my first choice is Universal Qi Wireless Charging Module - 60mm Forward MicroUSB. My second choice is IWAS4832ECEB220J50. It has a higher output voltage, near to what the battery will charge at and has built in shielding.

# Regulator
![(Block)](http://i65.tinypic.com/20fombn.jpg)          
For regulators, I have compared 3 buck boost and 1 buck regulator (1). Important design considerations for the regulators output current, mount types, and efficiency. The first option eliminated was MIC2172/3172 due to the lower max current, which may not be enough to power the mine. SC2440TETRT is eliminated next because it appears that we will only need a 5.0V rail. However, if we do opt for a 3.3V rail as well, the regulator circuit can be copied and the values can be adjusted to fit that need. I choose the MC34063A because it meets current requirements, use a buck boost configuration instead of just a buck, and has through hole as well as surface mount packages.