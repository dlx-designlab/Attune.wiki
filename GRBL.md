We use GRBL to control the X,Y,Z axis stepper motors on the self-positioning scope rig. 
We are using GRBL 1.1 which comes pre-installed on the RaspberryPi CNC Hat.
 
More information about working with and configuring GRBL can be found on the [GRBL Settings Wiki](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Configuration)

Latest Settings For our device v1.1:
```
$0=10 (step pulse, usec)
$1=25 (step idle delay, msec)
$2=0 (step port invert mask:00000000)
$3=1 (dir port invert mask:00000001)
$4=0 (step enable invert, bool)
$5=0 (limit pins invert, bool)
$6=0 (probe pin invert, bool)
$10=3 (status report mask:00000011)
$11=0.010 (junction deviation, mm)
$12=0.002 (arc tolerance, mm)
$13=0 (report inches, bool)
$20=1 (soft limits, bool)
$21=1 (hard limits, bool)
$22=1 (homing cycle, bool)
$23=0 (homing dir invert mask:00000000)
$24=100.000 (homing feed, mm/min)
$25=500.000 (homing seek, mm/min)
$26=250 (homing debounce, msec)
$27=1.000 (homing pull-off, mm)
$100=200.000 (x, step/mm)
$101=200.000 (y, step/mm)
$102=100.000 (z, step/mm)
$110=800.000 (x max rate, mm/min)
$111=800.000 (y max rate, mm/min)
$112=800.000 (z max rate, mm/min)
$120=100.000 (x accel, mm/sec^2)
$121=100.000 (y accel, mm/sec^2)
$122=100.000 (z accel, mm/sec^2)
$130=13.000 (x max travel, mm)
$131=14.000 (y max travel, mm)
$132=30.000 (z max travel, mm)

```

GRBL Settings update October 26th 2020:
```
$0=10
$1=25
$2=0
$3=1
$4=0
$5=0
$6=0
$10=3
$11=0.010
$12=0.002
$13=0
$20=1
$21=1
$22=1
$23=7
$24=400.000
$25=600.000
$26=250
$27=1.000
$30=1000
$31=0
$32=0
$100=200.000
$101=200.000
$102=100.000
$110=800.000
$111=800.000
$112=1200.000
$120=400.000
$121=400.000
$122=800.000
$130=13.000
$131=14.000
$132=25.000
```

