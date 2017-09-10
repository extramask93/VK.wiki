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
byte 0: 0x00,  
byte 1: buttons,  
byte 2: x,  
byte 3: y,  
byte 4: wheel,  
### For keyboard:  
byte 0: 0x01,  
byte 1: reserved,  
byte 2: modifiers -   
byte 3-8: key codes  
### For ip change:  
byte 0: reserved,  
byte 1-4: ip address(little endian),  
byte 5: port,  
byte 6-9: net mask address(little endian),  
byte 10-13: gateway address(little endian),    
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
