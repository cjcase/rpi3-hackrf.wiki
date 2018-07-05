# FAQ
Welcome to the rpi3-hackrf wiki!  
Please send me your questions through GitHub issues and your improvements through pull requests.  
Here are a list of common issues/questions with their solutions:  

## How do I change the volume?
Check `alsamixer` and `pulsemixer`, they both work on the command line.  
You can install any graphical pulseaudio mixer but a good one is pavucontrol: `pacman -Sy pavucontrol`

## I plugged in my headphones/speakers to the pi through the jack, how do I test it?
`aplay -c 2 -f S16_LE -r 44100 /dev/urandom`  
Press Ctrl+C to end the noise.

## How do I run HackRF in my Arch Linux install?
The juice in your Raspberry Pi 3 B+ is not enough for your SDR needs? Worry not! Making the HackRF chooch on your Arch Linux laptop is as easy as 1,2,3.  
 ```
 pacman -Syu gnuradio-companion gnuradio-osmosdr hackrf pulseaudio gqrx
 ```