# Accelerometer
![(Block)](http://i64.tinypic.com/2w5ssqe.jpg)

Has a Digital Motion Processor (DMP) which processes the data from the sensors.
This offloads the computational power and timing requirements needed for processing
the data on the microcontroller. The DMP processes this data and stores it in its
register or in a FIFO waiting to be read. It can also generate an interrupt using the
MPU's (the entire accelerometer chip) pin. Source: Page 25 of datasheet. Uses I2C.


# IR Transmitter
![(Block)](http://i64.tinypic.com/25s7uj6.jpg)
![(Block)](http://i64.tinypic.com/11tprhk.png)

# IR Receiver
![(Block)](http://i66.tinypic.com/2djqeiq.jpg)
![(Block)](http://i68.tinypic.com/fteszb.png)