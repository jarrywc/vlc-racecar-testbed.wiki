
***
## Hardware
- **Computer**: [NVidia Jetson AGX Xavier Developer Kit](https://developer.nvidia.com/embedded/jetson-agx-xavier-developer-kit)
- **I/O Multiplex**
  - [USB-C to USB-A 3.0 Adapter]()
  - [7-Port Amazon 12v Powered USB 3.0 Hub](https://racecarj.com)
- **Networking**
  - [USB 3.0 Wifi Dongle](https://racecarj.com)
- **VLC Signal Transmitters**:
    - 2 x [Adafruit’s 8X8 LED Matrix w/ I2C HT16K33 Backpack](https://www.adafruit.com/product/1049)
    - 1 x [6inch Red Oval LED Trailer Light CECOMINOD076167](https://www.amazon.com/Trailer-Sealed-Waterproof-Including-Grommet/dp/B014M7YMVE/ref=asc_df_B014M7YMVE/?tag=hyprod-20&linkCode=df0&hvadid=385216969418&hvpos=&hvnetw=g&hvrand=4352460972114130256&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9010952&hvtargid=pla-839382845264&psc=1&tag=&ref=&adgrpid=76842158325&hvpone=&hvptwo=&hvadid=385216969418&hvpos=&hvnetw=g&hvrand=4352460972114130256&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9010952&hvtargid=pla-839382845264)
- **Signal Transmission Logical Interface**: 
  - Tail 8x8 LED Matrix
      - I2C Bridge Hat on 12v board
  - Tail Large LED: 
    - 12V board
      - [n-Channel MOSFET P30N06LE](https://www.sparkfun.com/datasheets/Components/General/RFP30N06LE.pdf)
      - [7.5K ohm resistor](https://www.allelectronics.com/item/291-7.5k/7.5k-ohm-1/4-watt-resistor/1.html)
- **Signal Receiver**:
    - Low Frequency Light (50Hz):
        - SVO Data: [ZED 2 Camera](https://www.stereolabs.com/zed-2/
- **Position**:
    - Kit: [RaceCarJ](https://racecarj.com)
    - 2D Traversal: 
      - Motor Control: [Focbox VESC](https://racecarj.com)
      - Drive Train: [Traxxas Slash Platinum 4x4](https://racecarj.com)
    - 2D Control:
      - [Logitech F710 Controller]() w/ dongle on USB 3 Hub
    - 2D Environment Mapping: [RPLidar A3](https://www.slamtec.com/en/Lidar/A3)
    - IMU Sensor: [ZED 2 Camera](https://www.stereolabs.com/zed-2/)
- **Power**
    - 12V Devices (Computer, USB 3 Hub)
        - [Lithium ion battery 12v/6a 11aH](https://talentcell.com/lithium-ion-battery/12v/yb12011000-usb.html)
        - Circuit to bridge 12V power
            - Bridges 12v power from battery to Computer & USB 3 Hub
    - 5V Devices:
      - USB 2.0 / 3.0 Hardware
        - Connected to USB 3 Hub
        - Includes: RPLidar A3, ZED 2, 
      - 8x8 Tail LEDs
        - Circuit extends from 12v board
          - 1x 5v Regulator (L7805CV)
          - 1x 18 Ohm Resistor
          - 1x .1 uF Capacitor
    - Drive Train
      - [8.4V 3Ah NiMH Battery](https://racecarj.com)
***

## Software

Python Libraries needed are listed in [requirements.txt](https://github.com/ashwinashok/vlcracecar/blob/main/requirements.txt)


***

[comment]: <> (| Left-aligned | Center-aligned | Right-aligned |)

[comment]: <> (| :---         |     :---:      |          ---: |)

[comment]: <> (| git status   | git status     | git status    |)

[comment]: <> (| git diff     | git diff       | git diff      |)
