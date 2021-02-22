# Source
I'm using the UART from the spinalhdl lib (`Apb3UartCtrl`)

#Specification
115200 8N1 : 115.2 kBaud, 8 data bits, 1 stop bit, no parity, 3.3V
example packets: ...-------_-_______----... payload=1, ...-------_-_-___------------... payload = 11000101b

# Interface
APB3 interface as follows: