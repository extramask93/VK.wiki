# Keyboard protocol fromat:
## Structure:

``` 0               1               2               3   
    0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |  Packet Size  |  Packet ID    |	DATA(UP TO 29 BYTES) 	   |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```
## Data stucture:
### For mouse: 
byte 0: buttons(Left button=1, Right button=2),  
byte 1: x(signed),  
byte 2: y(signed),  
byte 3: wheel(signed),  
### For keyboard:   
byte 0: reserved,  
byte 1: modifiers - L_CTRL - 1, L_SHIFT - 2, L_ALT - 4, L_GUI - 8, R_CTRL - 16, R_SHIFT - 32,  
R_ALT - 64, R_GUI - 128,   
byte 2-7: key codes(according to HID standard)  
### For ip change:  
byte 0: reserved,  
byte 1-4: ip address(little endian),  
byte 5-6: port(little endian),  
byte 7-10: net mask address(little endian),  
byte 11-14: gateway address(little endian),    
### Rest:
Data structure is ignored.  
## Available Packet ID's:
|ID|
|--|
|_PROTOCOL_VER 0x01_|
_LOGIN_REQ 0x10_
_KEYBOARD_WRITE_REQ 0x30_
_MOUSE_WRITE_REQ 0x40_
_STATIC_IP_REQ 0x45_
_DISCONNECT_REQ 0xF0_
_UNSUPORTED_PROTOCOL 0xF1_
_LOGIN_FAILED 0xF2_
_LOGIN_OK 0xF3_
_REQUEST_FAILED 0xF4_
_REQUEST_OK 0xF5_

## Example communication(positive case):
```
      CLIENT				             SERVER
[PROTOCOL_VER]			->	
					<-  [REQUEST_OK]/[UNSUPORTED_PROTOCOL]
[LOGIN_REQ+DATA]	        ->	
					<-  [LOGIN_OK] /[LOGIN_FAILED]
[KEYBOARD_WRITE_REQ+DATA]	->
					<-  [REQUEST_OK]/[REQUEST_FAILED]
[DISCONNECT_REQ]		->	

```
