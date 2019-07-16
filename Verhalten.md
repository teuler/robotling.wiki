## "Verhalten"  

In der Konfigurationsdatei [`hexbug_config.py`](https://github.com/teuler/robotling/blob/master/code/hexbug_config.py) können weitere "Verhaltensweisen" aktiviert werden. Diese benötigen zum Teil weitere [Sensoren](https://github.com/teuler/robotling/wiki/Sensoren-etc) oder [Erweiterungen](https://github.com/teuler/robotling/wiki/Erweiterungen-und-Modifikationen).

**"Look around"** - Von Zeit zu Zeit "schaut" der Roboter umher, während die LED gelb pulsiert. Die Häufigkeit, mit der das Verhalten aufgerufen wird, kann man über die Konstante `DO_LOOK_AROUND` in `hexbug_config.py` steuern. 
```
DO_LOOK_AROUND   = const(30)   # =probabilty ([‰]) to activate behaviour
```
Der Wert wird in Promille angegeben, `0` schaltet das Verhalten aus. 

**"Take a nap"** - If activated, the roboter falls asleep from time to time. When this happens,
the processor and all on-board electronics go to deep sleep or are turned
off. The roboter wakes up after a random number of seconds.
(only with ESP32, needs `USE_POWER_SHD` enabled)
   '''
   DO_TAKE_NAPS     = const(0)    # =probability, [‰]to activate behaviour
   '''

 Find light source
# Uses a photodiode pair to home in on a light source. Give pins that connect
# to the photodiodes in `AI_CH_LIGHT_R` and `AI_CH_LIGHT_L`.
# (obviously, does not work together `DO_WALK_STRAIGHT`)
DO_FIND_LIGHT    = const(1)    # 1=enabled
AI_CH_LIGHT_R    = const(3)
AI_CH_LIGHT_L    = const(2)



Weiter zu [Sensoren etc.](https://github.com/teuler/robotling/wiki/Sensoren-etc)  
