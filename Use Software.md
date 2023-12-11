## Software Usage
### Drive Basic Path

#### Use drive_train.py

```
  $: python3 drive_train.py
  Enter speed: <input m/s>
  Enter duration: <input duration travel in seconds>
```

### Remote Control

#### Use joyful.py
    $: python3 joyful.py



### Lidar Data Collection

#### Use lidar.py
```
  $: python3 lidar.py
```

### Generate Bitstream



#### Use generate_bitstream.py


    $: python3 generate_bitstream.py <arg:duration in seconds>
    Generating Bitstream that will persist at 50Hz over <arg> seconds

A bitstream is stored in relative directory:

    DataLog/TXDATA/raw_bitsream_duration_<arg>.txt




### Transmit Bitstream



#### Use transmit.py

Arguments & options:

    -f or --frequency   
    : Frequency to transmit
    -r or --random   
    : Flag to set random bit transmission followed by the size of the bitstream
    -t or --times   
    : Number of times the random bitstream is to be repeated
    -s or --state
    : Set the permanent state of the LED at start (bit-flip method)
    -b or --bitfile for seconds   
    : Set the target file for bits to be transmitted

In command line:

    $: python3 generate_bitstream.py <arg:duration in seconds>
    Generating Bitstream that will persist at 50Hz over <arg> seconds

A bitstream is accessed from relative directory:

    DataLog/TXDATA/raw_bitsream_duration_<arg>.txt


### Stereo Camera Record



#### Use zed_thread.py

In command line:

    $: python3 zed_thread.py
    Generating Bitstream that will persist at 50Hz over <arg> seconds

A bitstream is accessed from relative directory:

    DataLog/TXDATA/raw_bitsream_duration_<arg>.txt

