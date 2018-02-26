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
- Query      :  SCR;query;source     source=0 => USB, source=1 => SD Card
- Ingesting  :  SCR;ingesting;percent
- Job done   : SCR;jobdone
- Failure    : SCR;failure




## Event
If the screen can send event (key press,...), you'll receive

EVENT;screename;param1

e.g.
EVENT;query;[0|1]  (ingest=1 or cancel=0)
EVENT;failure;0 or EVENT;jobdone;0 , user clicked ok