Welcome to the pi-window wiki!

<img src="https://user-images.githubusercontent.com/79371825/162803141-b2f40a1d-2ffa-4fe4-8c6d-aa6dc6b2eacb.jpeg" alt="" width="300">

I work in a small, depressing, and dingy basement office. I tried to make it a little less depressing by creating a fake window to give me at least somewhat of a view of the outside world. I fear that this somehow actually makes the whole place even _more_ depressing.

After each reboot, a script selects a random webcam stream URL from a playlist document and displays it full-screen on the TV. Currently, I have it set up to display one of the roof webcams operated by the University of Wisconsin department of Atmospheric and Oceanic Sciences: <https://www.aos.wisc.edu/weather/wx_obs/WebCam.html> 

***

## Hardware
- Raspberry Pi 2 Model B
  - Really any Raspberry Pi model should work for this project, but given how it seems near impossible to buy a Pi anywhere, I ended up just repurposing an old device that I had laying around
  - This version did not have its own built-in WiFi antenna, so I had to use a USB dongle. I also didn't have one of the super-small dongles and ended up using an absolute *unit* of a WiFi adapter. This did end up causing some problems later on...
- [ALFA Networks AWUS036AC](https://www.alfa.com.tw/products/awus036ac) - WiFi adapter that I ended up using
- Some used Westinghouse TV - it's a "flat screen" model, but damn is it chonky! I picked this up for around $40 from the [University's surplus auction](https://swapauction.wisc.edu/)

## Software
- Raspberry Pi OS with Desktop Environment
- VLC (comes installed natively)

### WiFi
The first order of business was to try and get this chonky WiFi adapter working with the Raspberry Pi. In an ideal world, it would have been plug-and-play magical "it just works" but of course we do not live in an ideal world. I had done some initial scouring to find out if anyone else had successfully used this particular device with a Raspberry Pi and from what I could tell... maybe? 

The actual NIC in the ALFA Networks device is "RTL8812AU" - and a handful of posts throughout the Raspberry Pi forums had mentioned a script that MrEngman had put together: <http://downloads.fars-robotics.net/wifi-drivers/install-wifi>. This script automatically detects kernel versions, hardware types, and searches for a matching driver and then installs it. I tried it out, and the script ran as expected... but couldn't find a matching driver version.

The issue seemed to be that all the available drivers for the "RTL8812AU" were only compatible with an older Raspberry Pi kernel version. So one option was to downgrade and hope for the best. That seemed less-than-ideal and more work than I wanted to do, so I kept searching. I eventually found some mentions that some people who had been trying to use [aircrack-ng](https://github.com/aircrack-ng) had been able to successfully get a newer version of this driver working—-and their GitHub repo included some info about getting it up and running on a Raspberry Pi as well: <https://github.com/aircrack-ng/rtl8812au#for-raspberry-rpi>

Thankfully these instructions were successfully and I was finally seeing blinking lights on the WiFi adapter and seeing a list of SSIDs in the WiFi menu. 

But then I ran into a new problem: every time I tried to connect to my home wifi network, the Pi would reboot itself. This also meant that each time when the Pi booted up, it would reach the stage where it tries to connect to known networks.... and then shut itself back off. Hardly an ideal situation.

As it turns out, this chonky WiFi adapter is pretty power hungry, and the Raspberry Pi was not getting enough voltage. At this point, I had just been using a random power brick from my "drawer of random cables and power bricks" (we all have one...) and it was only putting out 1 amp of power. I went back to the drawer and found a different brick, one that was rated to put out as much as 2A.

Based on some cursory Googling, the ALFA adapter uses as much as 500mA, and the Pi generally wants around 700mA, so the poor off-brand power brick just couldn't keep up. Swapping it out fixed the problem right away. This does, unfortunately, mean that I have to have two separate power cables for this whole window; the USB port built in to the TV doesn't put out enough voltage. If I just coughed up the $10-15 to buy a smaller WiFi dongle, this whole trouble could be averted, but I'm stubborn and in too deep at this point.

![IMG_4886](https://user-images.githubusercontent.com/79371825/162836981-f037de33-b614-4f5e-8ac5-18a3c0e10447.jpeg)



### Playing Videos