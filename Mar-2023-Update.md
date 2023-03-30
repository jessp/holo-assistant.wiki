# Overview
This month, I shipped a handful of changes to Maria. These sporadic updates might be he norm for a while--I really enjoy working on Maria, but need to punctuate work on this with other projects to stay sane-ish. I'll also note that I pushed a bunch of random one liner tweaks directly to main in the past couple weeks. That's not my proudest moment. I was prepping to be on a quick segment of the [Tom's Hardware Raspberry Pi Cast](https://www.youtube.com/watch?v=jItc9Cz7EyY) and was finding Maria a bit laggy in the days just before.

In addition to some very small improvements to the code (and the aforementioned tweaking of parameters in my SoundDevice input stream), I've set Maria up with a new dictionary skill as well as updated her 3D printed case.

# Updated Case

The goals for the case update were to better fit Maria's cone and hardware, as well as to move to a more modular construction (the walls are now printed separately) for cheaper iteration. I still encourage everyone to get creative and make their own base, as this one is still imperfect and a bit costly to 3D print.

If you _do_ want to make the updated case, 3D print:
* [Base for Raspberry Pi and peripherals (PLA FDM)](https://github.com/jessp/holo-assistant/blob/main/case/base.stl)
* [3x standard walls for the base (PA12 Nylon SLS)](https://github.com/jessp/holo-assistant/blob/main/case/main_wall.stl)
* [1x wall with USB hole for the base (PA12 Nylon SLS)](https://github.com/jessp/holo-assistant/blob/main/case/back_wall.stl)
* [Lid for base (PLA FDM)](https://github.com/jessp/holo-assistant/blob/main/case/base_lid.stl)
* [Crown structure for surrounding cone (PA12 Nylon SLS)](https://github.com/jessp/holo-assistant/blob/main/case/crown.stl)
* [Cap for crown structure (PLA FDM)](https://github.com/jessp/holo-assistant/blob/main/case/cap.stl)

![pieces](https://user-images.githubusercontent.com/3848662/228896153-4f20fe08-af9a-4c4a-a319-4e5a0b62c4d1.jpg)

Glue the walls together (I used "Super Glue") with the notches at the bottom facing inward. Snap fit the walls into the base.

![walls](https://user-images.githubusercontent.com/3848662/228896203-cf178ce5-a04a-45da-8037-8bb46ac02c0b.jpg)

From the image below, you can see where the usb hole faces relative to the other items extending from the base. Then rest the Pi and speaker in the base in the designated areas.

![top_view](https://user-images.githubusercontent.com/3848662/228896236-e1e0e097-5525-49c7-b844-ba6ef061659b.jpg)

Here it is assembled!

![assembled](https://user-images.githubusercontent.com/3848662/228896283-8518e7d9-bd66-4fb2-8494-e914547ac580.jpg)

# Dictionary Skill

I'm using the [Words API](https://www.wordsapi.com/) to give Maria the ability to define words when asked for the "meaning of," the "definition of" or to "define" something. I went with Words API since it had a nice (in my opinion) freemium model, and the definitions returned seem fairly complete and more naturalistic to speech.


https://user-images.githubusercontent.com/3848662/228904200-f8364c5f-0185-4275-9959-55e47b6b2901.mp4



Maria is still a WIP and buggy, but I think these updates are quite fun!