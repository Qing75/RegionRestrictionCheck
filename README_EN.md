## Introduction
This ad-free version runs from the repository root. It is based on [CoiaPrant/MediaUnlock_Test](https://github.com/CoiaPrant/MediaUnlock_Test)

+ Optimise Disneyplus accuracy

+ Add MyTVSuper

+ Add Dazn

+ Add Hulu Japan

+ Add Pretty Derby (Game)

+ Add Kancolle (Game)

+ Add Now E

+ Add Viu TV

+ Add U-NEXT VIDEO

+ Add Paravi

+ Optimise Abema accuracy

+ Add WOWOW

+ Add TVer

+ Add Hami Video

+ Add 4GTV

+ Add Sling TV

+ Add Pluto TV

+ Add HBO Max

+ Add Channel 4

+ Add ITV Hub

+ Add iQiyi

+ Add Hulu US

+ Add encoreTVB

+ Add LineTV TW

+ Add Viu.com

+ Add Niconico

+ Add Paramount+

+ Add KKTV

+ Add Peakcock TV

+ Add FOD

## How to use

**Make sure you have curl and python installed**

**General Use**
````bash
bash ./check.sh -E en
````

**Test IPv4 Result Only**
````bash
bash ./check.sh -E en -M 4
````

**Test IPv6 Result Only**
````bash
bash ./check.sh -E en -M 6
````

**Specify a Certain Interface to be Tested**
````bash
bash ./check.sh -E en -I eth0
````

**Or run in docker**
````docker
docker build -t regioncheck .
docker run --rm -ti --net=host regioncheck
````


## Thanks To
柠檬大佬, author of [Lemonbench](https://github.com/LemonBench/LemonBench)

