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

<img src="https://user-images.githubusercontent.com/79371825/162836981-f037de33-b614-4f5e-8ac5-18a3c0e10447.jpeg" alt="a photo of the back of a TV with a raspberry pi velcroed to it" width="500">



### Playing Videos

The video player script itself was actually incredibly straightforward. The basic gist is that it grabs a random line from [playlist.txt](https://github.com/bpettis/pi-window/blob/main/playlist.txt) and passes that URL along to VLC. Because we're playing a stream, it should (in theory) keep playing indefinitely. 

```
#! /bin/bash

echo "Starting fake window..."

echo "Setting DISPLAY variable..."
export DISPLAY=':0'

playlist_name="/home/pi/pi-window/playlist.txt"
video_count=1

echo "Attempting to launch VLC"
# Pick a random line from the playlist and send that to VLC
cvlc -f --aspect-ratio=9:16 $(shuf -n $video_count $playlist_name)

# --aspect-ratio=9:16

echo "Goodbye!"
```

The `shuf` is what does the magic. And by magic, I mean just selecting a random line from the specified file. I am using `cvlc` instead of `vlc` just to keep the GUI from popping open briefly before playback starts. The `--aspect-ratio` flag does exactly what you might expect, and forces an aspect ratio. In this case, I'm forcing a weird value to get the image to fit the screen when it's sideways. It does stretch the image, which is something I want to figure out how to fix.


One important note is to set the `DISPLAY` environment variable. This ensures that when the script is called from a different context (one without a display), the video still is output on the HDMI display. Additionally, when testing and connecting to the Pi over SSH, it's important to also set this variable:

`export DISPLAY=':0'`

VLC is able to "play" video as ASCII which is neat and interesting, but not what we're going for. 

Next, all I had to do was get the script to run at boot. For some reason, this is something I am notoriously bad at. It's probably because I've never taken the time to learn how to "properly" run scheduled script on a Raspberry Pi, but I always struggle with getting this to work. At first, I tried a simple cron job:
`@reboot /bin/sleep 30 && /home/pi/pi-window/start.sh &`

And this didn't work. I assumed it was something wrong with how the script was starting, so I tried creating a systemd service instead:

```
# Copy this file to /etc/systemd/system/window.service

[Install]
WantedBy=multi-user.target

[Unit]
Description=Fake Window
Wants=graphical.target
After=graphical.target

[Service]
Type=idle
User=pi
Environment=DISPLAY=:0
ExecStart=/home/pi/pi-window/start.sh
ExecStartPre=/bin/sleep 10
```
I did a `chmod 644` on the file and all the `systemctl enable` stuff, and still couldn't get it to work automatically. The service _did_ run when I manually started it after boot by running `systemctl restart window.service` but I couldn't get the scheduling to work so that it would start after boot. In retrospect, I think I needed to increase the `ExecStartPre` time to be even greater than 10 seconds.

In fact, that's basically what I ended up doing anyways when I went back to using cron to start the window:

`@reboot /bin/sleep 120 && /home/pi/pi-window/start.sh &`

I added this line to my crontab by running `crontab -e`

I increased the delay all the way to 2 minutes (120 seconds), which is more than what is needed but I'm not too worried about precision. The default desktop image is a nice waterfront picture to look at before the stream starts. It's important to include the `&` at the end of the line because otherwise it will hang the system waiting for start.sh to finish (which it will not until the stream ends... which it won't).

As one final note, I had to rotate the display because the TV is placed sideways. Because I have the desktop environment, I was able to use the Raspberry Pi OS display options GUI to rotate the display

Okay so once that was up and running, I just had to build the actual window...

### Building the Window Frame (aka Ben doesn't know how to build stuff properly)

I had a loose idea of how I wanted to build this thing, but really didn't do as much advanced planning as I should have... and instead figured out a lot of things along the way. It's just like they always say - measure once and cut twice!

<img src="https://user-images.githubusercontent.com/79371825/162839418-c448dba3-09af-490f-9359-0bcaf54cbc71.jpeg" alt="a flatscreen TV on the floor with a crude wood frame in front of it" width="500">

I started by taking the stand off the TV and approximating how large of a frame I wanted. I knew I needed to leave a bit of extra space so that the buttons could still be operated (the TV did not come with a remote). The lumber is just some short 2x4s from the bin at Home Depot. If I had an actual garage and a scrap pile, I'm sure I could have found what I needed there. 

<img src="https://user-images.githubusercontent.com/79371825/162839711-2984bdd2-7f7c-417b-af78-ba330b0660c4.jpeg" alt="a photo of a dog looking at a pile of lumber next to a TV" width="500">

I cut the pieces down to size, sanded them, and attached them with some large screws. To keep the TV from falling out the front of the window frame, I found some furniture anchors that I was supposed to use to keep some bookshelves from toppling over onto me, but never actually installed:

<img src="https://user-images.githubusercontent.com/79371825/162839836-72158f47-9efb-4b7d-b123-99d6dc45e384.jpeg" alt="some furniture anchors" width="500">

<img src="https://user-images.githubusercontent.com/79371825/162839867-b93ed8c3-dbb4-4bbd-b89a-745d7c4b7a64.jpeg" alt="the furniture anchor screwed into the window frame" width="500">

Finally I haphazardly put some scrap wood on the back of the frame--to keep the TV from falling out the back. 

<img src="https://user-images.githubusercontent.com/79371825/162840682-5b05dda0-adbc-4ecd-8c26-eac4e768fa03.jpeg" alt="a close up image of a piece of scrap wood screwed into the back of the frame" width="500">
<img src="https://user-images.githubusercontent.com/79371825/162840212-2e6b3049-78c4-4286-b8a6-ef835f12eb5f.jpeg" alt="a close up image of a piece of scrap wood screwed into the back of the frame" width="500">

At this point I was thinking to myself, "wow, this doesn't look half bad!" (In fact, it looked 75% bad)

<img src="https://user-images.githubusercontent.com/79371825/162840292-adb6d451-183b-47de-9284-f294a7234db2.jpeg" alt="the back of the TV held in place with scrap wood" width="500">
<img src="https://user-images.githubusercontent.com/79371825/162840320-290609d7-3124-4c2f-a191-45b0ae499ec0.jpeg" alt="the front of the TV held in place with furniture anchors" width="500">

This is out of order from how I actually did things, but the smarter thing at this point would have been to think more about how this frame would actually sit and how the curtain would me mounted. I ended up using some more scraps to make some feet things, and also added in this curtain rod kit that I had bought:

<img src="https://user-images.githubusercontent.com/79371825/162840455-37805158-51ec-46e6-9a69-24b0fec8399b.jpeg" alt="a photo of the untreated wood frame with a curtain rod at the top and feet things at the bottom" width="500">

At this point, the thing was technically a frame for my "window" but it looked _super_ ugly and I wanted it to look at least a bit better. So I bought some pre-made window moulding and because I simply cannot be asked to figure out miter angles, some pre-made window corners:

<img src="https://user-images.githubusercontent.com/79371825/162840919-74ce833c-aaa8-4c6e-9f7e-48399e9b5f3e.jpeg" alt="premade window moulding cut to the size and shape of the window frame" width="500">
<img src="https://user-images.githubusercontent.com/79371825/162840960-3cc1e3d6-2df6-478c-af63-11ef21138e37.jpeg" alt="premade moulding corners" width="500">

Finally I stained all the wood, glued the moulding to the frame, only had one major screw-up with measuring, and likely only inhaled _some_ toxic fumes!

<img src="https://user-images.githubusercontent.com/79371825/162841117-b666f23c-8f73-4c2b-b1ca-c890876d5097.jpeg" alt="the stained wood of the window frame on top of a blue tarp" width="500">
<img src="https://user-images.githubusercontent.com/79371825/162841180-c6458016-2577-4bf3-9e88-dccfdbe7809b.jpeg" alt="a close up image of two glued pieces of wood that did not line up" width="500">

The last step was to add some curtains, and then bring the thing in to liven up the office!

<img src="https://user-images.githubusercontent.com/79371825/162841655-d36ae522-54ca-465c-8ada-ed5e3649881a.jpeg" alt="a photo of a fake window that is actually a TV" width="250">
<img src="https://user-images.githubusercontent.com/79371825/162841675-ad3c6674-25cf-46cb-b0d7-9b934bc6c180.jpeg" alt="a photo of a fake window that is actually a TV" width="250">
<img src="https://user-images.githubusercontent.com/79371825/162841687-6eb560c9-1c0a-4762-8c10-80451fc9f964.jpeg" alt="a photo of a fake window that is actually a TV" width="250">

Are there things I could have done better? Yes, absolutely!
Am I going to go back and fix them? Almost certainly not!
Am I still proud of what I've done? Yes, absolutely!
