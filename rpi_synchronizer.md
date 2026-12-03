1. install Raspberry Pi OS（64-bit Lite)
2. install audio tools
$ sudo apt update && sudo apt install -y alsa-utils
$ aconnect -l
$ aconnect 20:0 24:0 // cnnection
$ aconnect -d 20:0 24:0 // disconnection
3. install software
$ sudo apt install -y jackd2 a2jmidid python3-pip python3-rtmidi
$ pip3 install --break-system-packages mido python-rtmidi
4. check if MIDI device is connected
$ aconnect -l

// software packages
$ sudp apt-get install -y fluidsynth

// start command
$ fliudsynth -a alsa -g 5 /usr/share/sounds/sf2/FluidR3_GM.sf2


// script run-piano.sh
#!/bin/bash

(STOP=$((SECONDS+5))
until [[ $SECONDS -ge $STOP || $(ps -C fluidsynth -o stat=) =~ S ]]; do:; done &&
aconnect 20:0 128:0 &)
fluidsynth -a alsa -g 5 /usr/share/sounds/sf2/FluidR3_GM.sf2

$ chmod a+x run-piano.sh
$ ./run-piaon.sh

// launch auto ~bash_profile
./run-piano.sh



