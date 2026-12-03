1. install Raspberry Pi OS（64-bit Lite) <br>
2. install audio tools <br>
$ sudo apt update && sudo apt install -y alsa-utils<br>
$ aconnect -l<br>
$ aconnect 20:0 24:0 // cnnection<br>
$ aconnect -d 20:0 24:0 // disconnection<br>
3. install software<br>
$ sudo apt install -y jackd2 a2jmidid python3-pip python3-rtmidi<br>
$ pip3 install --break-system-packages mido python-rtmidi<br>
4. check if MIDI device is connected<br>
$ aconnect -l<br>

// software packages<br>
$ sudp apt-get install -y fluidsynth<br>

// start command<br>
$ fliudsynth -a alsa -g 5 /usr/share/sounds/sf2/FluidR3_GM.sf2<br>


// script run-piano.sh<br>
#!/bin/bash<br>

(STOP=$((SECONDS+5))<br>
until [[ $SECONDS -ge $STOP || $(ps -C fluidsynth -o stat=) =~ S ]]; do:; done &&<br>
aconnect 20:0 128:0 &)<br>
fluidsynth -a alsa -g 5 /usr/share/sounds/sf2/FluidR3_GM.sf2<br>

$ chmod a+x run-piano.sh<br>
$ ./run-piaon.sh<br>

// launch auto ~bash_profile<br>
./run-piano.sh<br>


<br>
