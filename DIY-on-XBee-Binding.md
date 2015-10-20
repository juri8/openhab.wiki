# Binding configuration
_Example to add in openhab.cfg:_

         diyonxbee:serialPort=/dev/serial/by-id/usb-FTDI_FT232R_USB_UART_A702NX9M-if00-port0                                                                                
         diyonxbee:baudRate=9600                                                                                                                                            
 
# Item configuration

     Number  Living_Temperature      "Temperatur [%.1f °C]"          <temperature>   (GF_Living)     { diyonxbee="<0013A20040B40F18:Temperature" }
     Switch  Living_Motion           "Bewegung [MAP(de.map):%s]"     <present>       (GF_Living,GPresence)   { diyonxbee="<0013A20040B40F18:MOTION" }

(regard the > and < arrows that define in and out).


# Protocol

# Sample Arduino Sketch