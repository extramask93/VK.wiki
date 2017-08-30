# Keyboard protocol fromat:
## Structure:

``` 0               1               2               3   
    0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |  Packet Size  |  Packet ID    |	DATA(UP TO 29 BYTES) 	   |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```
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
