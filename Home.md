Welcome to the android_device_lge_c70n wiki!

###Partition table:
    Number  Start (sector)  End (sector)  Size       Code  Name
    1             1024            2047   512.0 KiB   FFFF  sbl1
    2             2048            3071   512.0 KiB   FFFF  tz
    3             3072            4095   512.0 KiB   FFFF  hyp
    4             4096            5119   512.0 KiB   FFFF  rpm
    5             5120            9215   2.0 MiB     FFFF  aboot
    6             9216           12287   1.5 MiB     0700  pad
    7            12288           13311   512.0 KiB   FFFF  sbl1bak
    8            13312           14335   512.0 KiB   FFFF  tzbak
    9            14336           15359   512.0 KiB   FFFF  hypbak
    10           15360           16383   512.0 KiB   FFFF  rpmbak
    11           16384           20479   2.0 MiB     FFFF  abootbak
    12           20480           53247   16.0 MiB    FFFF  misc
    13           53248           86015   16.0 MiB    0700  persist
    14           86016           87039   512.0 KiB   8301  metadata
    15           87040           90111   1.5 MiB     FFFF  modemst1
    16           90112           93183   1.5 MiB     FFFF  modemst2
    17           93184          142335   24.0 MiB    FFFF  laf
    18          142336          191487   24.0 MiB    FFFF  boot
    19          191488          240639   24.0 MiB    FFFF  recovery
    20          240640          243711   1.5 MiB     FFFF  fsg
    21          243712          244735   512.0 KiB   FFFF  fsc
    22          244736          245759   512.0 KiB   FFFF  ssd
    23          245760          246783   512.0 KiB   FFFF  DDR
    24          246784          247807   512.0 KiB   FFFF  sec
    25          247808          248831   512.0 KiB   FFFF  encrypt
    26          248832          249855   512.0 KiB   FFFF  eksst
    27          249856          258047   4.0 MiB     0700  persist-lg
    28          258048          266239   4.0 MiB     0700  persistent
    29          266240          267263   512.0 KiB   FFFF  rct
    30          267264          283647   8.0 MiB     0700  sns
    31          283648          488447   100.0 MiB   0700  cust
    32          488448          553983   32.0 MiB    FFFF  factory
    33          553984          619519   32.0 MiB    FFFF  fota
    34          619520          635903   8.0 MiB     0700  drm
    35          635904          685055   24.0 MiB    0700  mpt
    36          685056          816127   64.0 MiB    0700  modem  
    37          816128         5849293   2.4 GiB     0700  system
    38         5849294         7590093   850.0 MiB   0700  cache
    39         7590094        15077375   3.6 GiB     0700  userdata
    40        15077376        15269854   94.0 MiB    0700  grow

