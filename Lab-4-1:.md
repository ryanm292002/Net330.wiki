# Console access to multi layer switch


-plug serial-console cable (in this case console-usb acting as serial) console into back of switch

-in device manager you can see which COM port the switch is using, save that port for putty

- **to putty into switch under serial settings edit:**
1.Serial Line to Connect: COM port from Step 2
2. Bits per sec    :  9600 
3. Data bits       :     8 
4. Parity          :  none 
5. Stop bits       :     1 
6. Flow control    :  none

- Back on main session page: 
1. change the connection type to serial 
2. change serial line to serial port (ex. COM4) found in device manager


# HELPFUL TIPS AND COMMANDS IN THE CLI
- Say no for setup wizard

- 'en' enter privileged mode

- 'write erase' erases NVRAM and removes all files

- 'reload' , 'no' or else switch will reload the config

- in privleged mode: "show run" shows defualt config for swith

- enter config t mode 'hostname blahblah' to change hostname
- HAVE TO BE IN PRIVILEGED MODE TO RUN SHOW RUN


 