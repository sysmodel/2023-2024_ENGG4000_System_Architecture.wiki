# # /*---------- Set the order for gyroscope and acceleration ------------------------------------------------
   ##  //----------------------- Accelerometer --------------------------------------------
    //For enabling Accelerometer write to REG_ACCEL_CTRL(0x10) as follows:
    //By default it is in power down mode, and scale is at +/-2g.
    
    //8-Bit value legend
    //(4 bits for frequency) (2 bits for scale) (1 bit LPF filtering option) (last bit by default '0')
    
    //-------------- For Scale of +/-2g -------------------------------------
    //Low power mode
    //Power down:   0000 00 0 0 - 0x00
    //1.6Hz:        1011 00 0 0 - 0xB0
    //12.5Hz:       0001 00 0 0 - 0x10
    //26Hz:         0010 00 0 0 - 0x20
    //52Hz:         0011 00 0 0 - 0x30
    //104Hz:        0100 00 0 0 - 0x40
    //208Hz:        0101 00 0 0 - 0x50

    //High Performance mode
    //416Hz:        0110 00 0 0 - 0x60
    //833Hz:        0111 00 0 0 - 0x70
    //1.67kHz:      1000 00 0 0 - 0x80
    
    //-------------- For Scale of +/-4g -------------------------------------
    //Low power mode
    //Power down:   0000 00 0 0 - 0x00
    //1.6Hz:        1011 10 0 0 - 0xB8
    //12.5Hz:       0001 10 0 0 - 0x18
    //26Hz:         0010 10 0 0 - 0x28
    //52Hz:         0011 10 0 0 - 0x38
    //104Hz:        0100 10 0 0 - 0x48
    //208Hz:        0101 10 0 0 - 0x58

    //High Performance mode
    //416Hz:        0110 10 0 0 - 0x68
    //833Hz:        0111 10 0 0 - 0x78
    //1.67kHz:      1000 10 0 0 - 0x88

    //-------------- For Scale of +/-8g -------------------------------------
    //Low power mode
    //Power down:   0000 00 0 0 - 0x00
    //1.6Hz:        1011 11 0 0 - 0xBC
    //12.5Hz:       0001 11 0 0 - 0x1C
    //26Hz:         0010 11 0 0 - 0x2C
    //52Hz:         0011 11 0 0 - 0x3C
    //104Hz:        0100 11 0 0 - 0x4C
    //208Hz:        0101 11 0 0 - 0x5C

    //High Performance mode
    //416Hz:        0110 11 0 0 - 0x6C
    //833Hz:        0111 11 0 0 - 0x7C
    //1.67kHz:      1000 11 0 0 - 0x8C

    //-------------- For Scale of +/-16g -------------------------------------
    //Low power mode
    //Power down:   0000 00 0 0 - 0x00
    //1.6Hz:        1011 01 0 0 - 0xB4
    //12.5Hz:       0001 01 0 0 - 0x14
    //26Hz:         0010 01 0 0 - 0x24
    //52Hz:         0011 01 0 0 - 0x34
    //104Hz:        0100 01 0 0 - 0x44
    //208Hz:        0101 01 0 0 - 0x54

    //High Performance mode
    //416Hz:        0110 01 0 0 - 0x64
    //833Hz:        0111 01 0 0 - 0x74
    //1.67kHz:      1000 01 0 0 - 0x84
    //----------------------------------------------------------------------------

    ## //-------------------- Gryscope ---------------------------------------------
    //For enabling Gyroscope write to REG_GYRO_CTRL(0x11) as follows:
    //By default it is in 208Hz, and scale is at 500dps.
    
    //8-Bit value legend
    //(4 bits for frequency) (2 bits for scale) (1 bit LPF filtering option) (last bit by default '0')
    
    //-------------- For Scale of +/-250dps -------------------------------------
    //Low power mode
    //Power down:   0000 00 0 0 - 0x00
    //12.5Hz:       0001 00 0 0 - 0x10
    //26Hz:         0010 00 0 0 - 0x20
    //52Hz:         0011 00 0 0 - 0x30
    //104Hz:        0100 00 0 0 - 0x40
    //208Hz:        0101 00 0 0 - 0x50

    //High Performance mode
    //416Hz:        0110 00 0 0 - 0x60
    //833Hz:        0111 00 0 0 - 0x70
    //1.67kHz:      1000 00 0 0 - 0x80
    
    //-------------- For Scale of +/-500dps -------------------------------------
    //Low power mode
    //Power down:   0000 00 0 0 - 0x00
    //12.5Hz:       0001 01 0 0 - 0x14
    //26Hz:         0010 01 0 0 - 0x24
    //52Hz:         0011 01 0 0 - 0x34
    //104Hz:        0100 01 0 0 - 0x44
    //208Hz:        0101 01 0 0 - 0x54

    //High Performance mode
    //416Hz:        0110 01 0 0 - 0x64
    //833Hz:        0111 01 0 0 - 0x74
    //1.67kHz:      1000 01 0 0 - 0x84

    //-------------- For Scale of +/-1000dps -------------------------------------
    //Low power mode
    //Power down:   0000 10 0 0 - 0x00
    //12.5Hz:       0001 10 0 0 - 0x18
    //26Hz:         0010 10 0 0 - 0x28
    //52Hz:         0011 10 0 0 - 0x38
    //104Hz:        0100 10 0 0 - 0x48
    //208Hz:        0101 10 0 0 - 0x58

    //High Performance mode
    //416Hz:        0110 10 0 0 - 0x68
    //833Hz:        0111 10 0 0 - 0x78
    //1.67kHz:      1000 10 0 0 - 0x88

    //-------------- For Scale of +/-2000dps -------------------------------------
    //Low power mode
    //Power down:   0000 00 0 0 - 0x00
    //12.5Hz:       0001 11 0 0 - 0x1C
    //26Hz:         0010 11 0 0 - 0x2C
    //52Hz:         0011 11 0 0 - 0x3C
    //104Hz:        0100 11 0 0 - 0x4C
    //208Hz:        0101 11 0 0 - 0x5C

    //High Performance mode
    //416Hz:        0110 11 0 0 - 0x6C
    //833Hz:        0111 11 0 0 - 0x7C
    //1.67kHz:      1000 11 0 0 - 0x8C
//------------------------------------------------------------------------------*/