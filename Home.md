# TouchScreen Wiki
## Startup

HB must send
READY
and wait to get
GO

## Creating screen

Create a page :
SCR;screename[;param1][;param2]

Exemple : 

- IdleScreen :  SCR;idle;battery_charge;free_space_in_GB
- Boot       :  SCR;boot
- Query      :   SCR;query
                   Event:   EVT;query;[0|1]  (ingest or cancel)


## Event
If the screen can send event (key press,...), you'll receive

EVT;screename;param1

e.g.
EVT;ingest;1