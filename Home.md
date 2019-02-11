Welcome to my FB-88 Midi switchboard shield for Arduino/Nano !
![FB-88 Arduino/Nano shield to create your own Midi footswitch or Midi upgrade for your guitar preamp/amp](https://medias.audiofanzine.com/images/thumbs3/carvin-quad-x-amp-2464779.jpg)
This was a project to create a footswitch for my old Carvin Quad-X electric guitar preamplifier from the 90s'.

Carvin has manufactured a proprietary footswitch for it, the FS-77, with a negative voltage logic on the DB9 connector reserved to it on the Quad-X preamp.

It looks simple and easy to replace the FS-77 footswitch with an Arduino/Nano, but needing some "interface" to avoid to destroy the Nano due to the negative voltage at the Quad-X input (0 and -15V).

After having done some first tests with the Arduino/Nano, I have decided to create an interface, a board usualy named "a shield" ready to receive an Arduino Nano ith the correct socket, but to do more than required to create a board more "universal" than this project only, for few musician of my friends... The FB-88 was born !

So, this FB-88 is a perfect interface (yes, yes !) to connect any Arduino/Nano to some special audio equipment in any positive voltage from ground to +40V, negative from ground to -40V, or symetrical surrounding the ground reference for about +- 22V. And my FB-88 interface protects the Arduino/Nano from the human body electrostatic discharges until 8kV ! Yes, it works !

Rather to let a strict minimum possibilities as the old, rare, and too high priced FS-77 when found as second hand on eBay or other musician WEB site or forum, I have added a kind of automatic/instinctive memorisation capability, storing the REV/FX/EQ status for each preamp 4 channels, restoring these status at each channel recalling. Only one push to do on the channel section switch, fast and easy !

And, I have finaly added a Midi standard interface because the Quad-X already have one, but not authorising to select/unselect the effects status remotely, only the channels ! Yes, this seems odd but it's true ! As the footswitch as a full access to them, adding Midi to it let me to send Midi instructions to use REV/FX/EQ remotely from a Midi software as example.

![FB-88 Arduino/Nano shield to create your own Midi footswitch or Midi upgrade for your guitar preamp/amp](https://scontent-cdt1-1.xx.fbcdn.net/v/t1.0-9/46638508_10156358244858451_2031950238918377472_n.jpg?_nc_cat=100&_nc_ht=scontent-cdt1-1.xx&oh=349f689ce820660463efe57dcd7a7815&oe=5CEB160C)

And now, the piece of cake : anybody can upgrade any old guitar preamp or amp by adding Midi control to some having not !!!
Using this FB-88 do the job, my friends ! 

My FB-88 not only listen Midi instructions , but also send them at each button pushed. Not only one, but as you want !
Imagine when you push Chan1 button on my footswitch, not only you are changing the channel on your "so good amp having the best tone" but you are sending Midi instructions to other Midi compatible equipments, multi-effect machine, pedals, PC software, perharps switching color lights "in your face" on stage, any Midi machine, realy.

And, as the 8 inputs for switches are analog inputs in fact, not only ON/OFF states, you can plug few expression pedals (those with analog potentiometer inside) which will send Midi CC values to other Midi compliant equipments, to drive volume level, gain, disto, filters, wha-wha, effect deep, light color and intensity, or what you want guys ! Magic, isn't it ?

I own an old but running too FCB-1010 Behringer wich is ok for lot of use, but I override the possibilities because of the number of Midi instructions and logic limitations of the FC-1010. My FB-88 can do more and any user can modify the Source Code to stick to his own use. This is the paradise when Open Source, no ? You can correct my code, improve it, replace it, as you want.

Have fun with it and let me know what you are doing with !

If you want one FB-88 complete card, all components populated, fully checked by myself, with or without the Arduino/Nano provided with, you can found it there (to share the PCBs and project lost time cost) :

https://www.quintium.fr/19-musiciens

Mine, in an home-made enclosure :
![](https://medias.audiofanzine.com/images/thumbs3/carvin-quad-x-amp-2464780.jpg)

Best Regards,
Francois BERGERET