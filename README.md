# keyboard

<a href="https://postimg.cc/QVXSZBh9" target="_blank"><img src="https://i.postimg.cc/QVXSZBh9/Screenshot-2026-08-13-at-10-50-44-pm.jpg" alt="Screenshot-2026-08-13-at-10-50-44-pm"></a> <a href="https://postimg.cc/w36FYtgh" target="_blank"><img src="https://i.postimg.cc/w36FYtgh/Screenshot-2026-08-13-at-10-51-06-pm.jpg" alt="Screenshot-2026-08-13-at-10-51-06-pm"></a><br><br>
<a href="https://postimg.cc/4nJwRKsP" target="_blank"><img src="https://i.postimg.cc/4nJwRKsP/Screenshot-2026-08-13-at-10-51-52-pm.jpg" alt="Screenshot-2026-08-13-at-10-51-52-pm"></a> <a href="https://postimg.cc/149M1gsK" target="_blank"><img src="https://i.postimg.cc/149M1gsK/Screenshot-2026-08-13-at-10-52-20-pm.jpg" alt="Screenshot-2026-08-13-at-10-52-20-pm"></a><br><br>
<a href="https://postimg.cc/Jt1KCyM5" target="_blank"><img src="https://i.postimg.cc/Jt1KCyM5/Screenshot-2026-08-13-at-10-52-36-pm.jpg" alt="Screenshot-2026-08-13-at-10-52-36-pm"></a> <a href="https://postimg.cc/0r8Z16PV" target="_blank"><img src="https://i.postimg.cc/0r8Z16PV/Screenshot-2026-08-13-at-10-53-35-pm.jpg" alt="Screenshot-2026-08-13-at-10-53-35-pm"></a><br><br>
<a href="https://postimg.cc/xq0gVkns" target="_blank"><img src="https://i.postimg.cc/xq0gVkns/Screenshot-2026-08-13-at-10-53-54-pm.jpg" alt="Screenshot-2026-08-13-at-10-53-54-pm"></a> 

---
title: "keyboard"
github: "https://github.com/TaminoDesign/keyboard"
description: "This is my very first venture into the world of mechanical keyboards (before being a laptop user never really felt the need for one). So I wanted to play it safe and just created a very standard layout, but I did include some backlighting."
created_at: "2026-07-28"
total_time: "24h 58m"
---

# keyboard

# July 18, 2026: Planning
<!-- fabricate:entry 1103 -->

I have gone for a semi-custom 60% layout, which I think will work well for my needs. It is in a Mac-style layout (e.g., Command key and Option). You can find the sketch of the layout in the repo.
![planning of the keys I want](https://fabricate.hackclub-assets.com/d456673284ff6988777eb2ee50bd5c1b92bf680308da419700fabfef61ad8549/image-jpeg/IMG_1104.JPG)

**Total time spent: 30m**

# July 19, 2026: Schematic
<!-- fabricate:entry 1104 -->

Finished with the schematic layout, I had some trouble figuring out how to best arrange them and needed to do some research to find out if the exact placement was important at this point. Turns out the final sizes are only relevant in the next set, so could have saved myself some time. Well, anyway, looking good, moving on to the actual PCB

![Final schematic layout](https://fabricate.hackclub-assets.com/a58efffd8806f741247d64895559700bdbc0bea95e5f5502da5c34e978a3d5b2/image-png/Screenshot%202026-08-13%20at%2010.50.44%20pm.png)

**Total time spent: 2h**

# July 21, 2026: PCB
<!-- fabricate:entry 1105 -->

The PCB is finally done. I can't believe it took this long. I had so many issues; the first was realising that the switch cutouts need to be placed in the correct order, as in the schematic. Of course, I only realised this after placing all of them. The next thing to go wrong was realising that I had added too many rows to the schematic, so that had to change. And finally, it turns out I assigned the rows and columns in the wrong order, so I couldn't draw the traces on the board, meaning back to the schematic. To be honest, there still is the issue of switches over my Raspberry Pi; I'm not sure if it will work, but I think/hope that if it doesn't, I can just ignore those and cover them up (they are extra switches), so let's see. But the good news is that it's finished.

![Final PCB design](https://fabricate.hackclub-assets.com/d614bee0d485a8a2dd6a32186d97a18caf12a5ccc4a13c15faf69e2d5f395f5a/image-png/Screenshot%202026-08-13%20at%2010.51.06%20pm.png)

**Total time spent: 4h 40m**

# July 24, 2026: PCB part 2
<!-- fabricate:entry 1106 -->

When you think something is finished but it isn't. In my original design, I had switches over top of the Pi; to be honest, I'm not sure if it would have been a problem, but I don't want to risk it. So I had to go and make changes to the schematic, and because I had already added all the tracks to the PCB and then moved switches about, that had to be redone. I mean, I'm glad I decided to do it; getting the PCB and finding that it doesn't work because of strange switch placement would have been so bad.

![image of the Pi on the PCB](https://fabricate.hackclub-assets.com/8284921f32a7c78dce366d1acc2ba9e7007caed1fd75445904e9a8cd8b1141ea/image-png/Screenshot%202026-08-13%20at%2010.52.36%20pm.png)

**Total time spent: 2h**

# July 26, 2026: Key switch research
<!-- fabricate:entry 1107 -->

Yep, this was a rabbit hole if there ever was one. I knew a very little bit about the actual switches, just that there are three overall categories. So I really did spend 4 hours researching and comparing. Now I think I always knew I wanted linear switches; I have been typing on laptops my whole life, so I'm just so used to it. What really threw me was the sound: clicky, deep, silent, tappy, loud, medium or quiet. I pretty quickly found out I don't like the clicky to annoying and loud, then found some medium ones that were nice and deep and thought I had found the best ones. But when I thought about them being louder than my laptop, it just seemed too much (I need quiet to concentrate). So, abandoning everything, I started looking into silent switches, found out that silent doesn't really mean silent, just quieter and that even that varied a lot. After many sound tests and reading, I found the TTC Frozen V2 and the Outemu Peach V2. Those seem like the best ones for me; the TTCs are a little more expensive, but they are a lot nicer. I'm really not sure what the budget is, so if constrained, I will go for the Outemu; if not, then the TTC. Both are extremely quiet but still have a deeper sound signature and are not clacky. Well, that concluded my search, just have to find the rest of the components. 

![switch research](https://fabricate.hackclub-assets.com/93a8e147fb222396f8c0e53b5c29a8d075f0e1c53cbab2f41fbb29cb74973762/image-png/switches.png)

**Total time spent: 4h**

# July 26, 2026 (entry 2): Case
<!-- fabricate:entry 1108 -->

I actually do have experience with CAD, well at least some. I have used Blender and Tinkercad before for small projects. Anyway, Onshape was quite a learning curve; the way you can't just move objects but need to use the transform tool definitely needed some wrapping my heard round. But my worst error was connecting the bottom and the top part of the case. I had no idea Onshape had a 'part' system that connected all objects together if I didn't create a new part. Well, anyway, that took its time; I got the hang of it after some time, and the case is finished. I just hope I have all the measurements and cutouts correct.

![case design in onshape](https://fabricate.hackclub-assets.com/8d0414c0bafbc91ddb7054791f376cf36013b2c409bc99cdad2044f9f3e762fb/image-png/Screenshot%202026-08-13%20at%2010.53.35%20pm.png)

Like to the Onshape file: https://cad.onshape.com/documents/2586bd28e0163321bcefb98d/w/22cbb18d3467a40001aad52c/e/a9439bb21eb842022fdd70c8?renderMode=0&uiState=6adaeeaf906bb97b8fde1ceb

**Total time spent: 4h**

# July 27, 2026: PCB LED
<!-- fabricate:entry 1109 -->

Well, I always think I'm done with my PCB, but it always comes back. I mean, I would like to squarely put the blame on a family member who pointed out that LED light would make it much better. So that was a tedious task adding an LED per key and wiring it up. I did some research, and it seems some people put a capacitor in front of every single LED while others don't. I didn't do it as my wiring is complicated enough. But I'm really unsure of what to do. 

![PCB with LEDs](https://fabricate.hackclub-assets.com/1998e985169dabda1f3a63800bc83994dddcf4ebc372204ebabd147e891edfc2/image-png/Screenshot%202026-08-13%20at%2010.52.20%20pm.png)

**Total time spent: 4h**

# July 28, 2026: PCB LED part 2
<!-- fabricate:entry 1110 -->

Well, guess what wouldn't stop haunting me. From some quick research and talking to others in Slack, it seems like I added a bulk capacitor instead of Ceramic Capacitors on the LEDs themselves. So I had to update the schematic, and when I went to update the PCB from the schematic turns out some of the switches are in the wrong place, so those had to be replaced again. Of course, when I saw that some switches were gone, so were some of the Diodes. So that was a process of cleaning up the board and adding the new capacitors to the correct places. But I think this is it; I'm ready to submit.

![PCB with LEDs](https://fabricate.hackclub-assets.com/d99bc702c40ba7597b404425ad8c5bda32446c3c7da08a2294a31e089b178c32/image-png/Screenshot%202026-08-13%20at%2010.51.52%20pm.png)

**Total time spent: 2h 30m**

# December 29, 2026: Created software and added a .step with case and PCB
<!-- fabricate:entry 8349 -->

Now I know it's a bad idea to stop working on a project for 2 months, although I just can't change the fact that it was exam season (at least in New Zealand). Anyway, I started off by rebuilding my keyboard in Keyboard Layout Editor, as I did not save the original. Then, with the great RMK/Vial guide, I created the files. I must admit that I was a little confused at times about where and how to enter the data from KLE, but it worked out.
![](https://fabricate.hackclub-assets.com/56893df239d16f1f4e5a8751cbace716fff943d59daeea231febc8698c085a92/image-png/keyboard-layout.png)

**Total time spent: 1h 18m**
