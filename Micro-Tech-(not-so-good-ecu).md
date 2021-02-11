### References:
- https://www.rx7club.com/microtech-111/newbie-microtech-tuning-tips-1088559/

### Drawbacks:
- No closed loop AFR controls. 
- No 3D ignition map. 
- Terrible interpolation, 
- no configurable I/O, 
- no engine protection features at all, 
- no saving maps to disk, 
- no advanced data logging, 
- must go back to Microtech for config changes, 
- serial port interface, 
- the need for a $100 hardware dongle

### Pointers:
These are meant to be NEWBIE tuning tips, like Microtech tuning for dummies style. This may sound like common sense to many of you, but we all have to start somewhere. I certainly would have found this helpful if I were reading it a month ago. As a side note, I only street tuned cruise and upto 3 psi due to lack of traction.

First off, you need to follow the microtech instructions. Set your TPS. Get a base timing map from the sticky. Make sure all your sensors work. Set your static timing with light. You also probably need a wideband.

Also keep in mind that you need to make sure that the engine is mechanically sound. Make sure you don't have large manifold leak. Make sure your fuel pressure is ~45psi at atm pressure. Make sure your oil pressure, etc is good.

As silly as it sounds, you don't want to start tuning until you have all the basics and mechanical stuff absolutely perfect. Tuning won't fix those.

Here are some pointers once you have the basics done. I will just list them.

1. Do not change the fuel map until the engine is fully warmed up. You can modify coolant temp - fuel correction map until the engine is warmed up. Idea is slowly turn down fuel correction factor until 84*C = 0%. You can also play with PUMP COLD function at a later time if necessary.
1. Once your coolant temp is at 84*C, you can start tuning in matrix mode. When tuning idle, don't chase after AFR, chase after how engine runs. Idea is to make the idle as lean as possible as long as the engine likes it.
1. HOT START issues or engine dying after coming to a stop from a spirited drive. You fix this by adding fuel and timing to RPM=500 boxes. You can hit RPM = 500 when you're slowly engaging clutch at idle. Add fuel / little timing at RPM=500 @ vacuum until engine will always bounce back to RPM=1200 or so once it dips to 500.
1. Don't subtract fuel with hotter air temp when tuning. Once the engine bay is heat soaked, the air temp can hit some f'ing high numbers despite normal ambient temp and screw up your tune. I set air temp correction value to 0% across the entire range when tuning. I suppose I can modify these later once everything runs perfectly.
1. Hesitation when pressing accelerator pedal at vacuum cruise. This is usually caused by lean spot which you can confirm with AFR. I also found that increasing PUMP function isn't enough to fix this hesitation. You need to add fuel to 0"Hg box at the RPM at which you experience hesitation. It's because when you press on accelerator pedal briskly while cruising, your MAP will quickly change to 0"Hg. If your 0"Hg box is lean, you'll experience hesitation.
1. This brings me to the next point. I find that MOST hesitation issues are due to lean spot or lack of timing. Hesitation can feel like clutch jerking you back and forth when you're moving. It can also be a split second hesitation right after you press the gas pedal to rev the engine.
1. When your RPM drops below idle point when you let go of gas, increase fuel at 30"Hg IDLE and 24"Hg IDLE. It's because when you let go of pedal, you're using idle map at high vacuum. Your RPM dips because your idle map at high vacuum is too lean.
1. When you're chasing after a specific AFR number, don't just change one box on the matrix. Change 1-2 boxes around your problem area toward the target AFR.
1. Once you make some adjustments while cruising. Pull aside periodically and smooth out the curves with graphs. This will help smooth things out tremendously.

There are many more pointers, but I just can't remember them all. Besides, I have a huge headache from what's certain to be a mild carbon monoxide poisoning, so I will report more as I regain some brain functions back.
