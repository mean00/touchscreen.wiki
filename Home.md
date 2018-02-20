# TouchScreen Wiki
## Startup

HB must send
READY
and wait to get
GO

## Creating screen

Create a page :
SCR;screename[;param1][;param2]

Exemple : Idle screen

SCR;dummy;battery_charge;free_space_in_GB

## Event
If the screen can send event (key press,...), you'll receive

EVT;screename;param1

e.g.
EVT;ingest;1