# RP2040 Drivers
This repo contains all of the driver code for the TocoSat project, allowing for this rpeo to be used as a submodule in other projects to ensure consistency between projects.


## Example functions
For I2C devices the following function structure is used.
This example shows a void function, this may change depending on the function and shows the typical function inputs required. Inside the function shows a typical write and read request to an I2C device. You write the address of the register you want to read from to the device then listen for a reply. 

```c
void function_name(i2c_inst_t *i2c_inst , uint8_t device_address){

    uint8_t buffer[2] = {0};

    // Write to init a read
    uint8_t reg = REG_ADDRESS;  // REG addresss field should be a pointer so a temporary variable is created to handle this
    i2c_write_blocking(i2c_inst, device_address, &reg, 1, false);
    
    i2c_read_blocking(i2c_inst, device_address, buffer, 2, false);

    uint16_t value = (buffer[0] << 8) | buffer[1];
}
```

# Rules
Device regsiter will be defined in the `.c` file as a `static const DATATYPE`.


## TODO
Add a sensor struct that all drivers follow to all passing of a single structure to funtion calls instead.

