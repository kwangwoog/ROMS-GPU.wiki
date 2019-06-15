$ nvidia-smi  -q -i 0 -d CLOCK

==============NVSMI LOG==============
[...]
    Applications Clocks
        Graphics                    : 745 MHz
        Memory                      : 3004 MHz
    Default Applications Clocks
        Graphics                    : 745 MHz
        Memory                      : 3004 MHz
[...]

$ sudo nvidia-smi -pm ENABLED -i 0
Enabled persistence mode for GPU 0000:04:00.0.
All done.

$ nvidia-smi  -q -i 0 -d SUPPORTED_CLOCKS

==============NVSMI LOG==============

Timestamp                           : Wed Oct 29 08:31:22 2014
Driver Version                      : 340.32

Attached GPUs                       : 6
GPU 0000:04:00.0
    Supported Clocks
        Memory                      : 3004 MHz
            Graphics                : 875 MHz
            Graphics                : 810 MHz
            Graphics                : 745 MHz
            Graphics                : 666 MHz
        Memory                      : 324 MHz
            Graphics                : 324 MHz

$ sudo nvidia-smi -ac 3004,875 -i 0
Applications clocks set to "(MEM 3004, SM 875)" for GPU 0000:04:00.0
All done.

Resetting the default is possible with the -rac (“reset application clocks) option.

$ sudo nvidia-smi  -rac -i 0
All done.