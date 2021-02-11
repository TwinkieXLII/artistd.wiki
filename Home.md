Welcome to the artistd wiki!




This has been asked an answered, discussed, rehashed, resurrected, and exorcised sooo many times in sooo many groups, that I've now have written and saved the following FAQ that I will just copy/paste every time I see this question/topic.
Do we have a Wiki?: Yes
Is it in the Wiki?: No
Why is it not in the Wiki?: See first and second questions
Why oh Why are Cura's Print Time estimates soooo much shorter than my [Printer Manufacturer and Model] actually takes to print? I've (not) searched for an answer (Google, Bing, DuckDuckGo, Facebook don't work where I live), so I have no idea. Please help.
TL;DR (ADHD):
The Acceleration and Jerk values in Cura default to ridiculously high values that most budget printers cannot achieve. By adjusting these values in Cura to those used by your printer's firmware, your Cura Print Time Estimates will be within ~ +/-10% of actual. This applies to any other slicer that allows Acceleration and Jerk Values to be modified.
For even better estimates, use OctoPrint with the Print Time Genius Plugin.
For the 10% still reading:
* Acceleration: How quickly the printer changes speed in mm/s^2
* Jerk: Basically how quickly a printer slows down and speeds up again when changing direction
* Junction Deviation: Note that Jerk is being replaced in modern firmware with Junction Deviation which better defines how much a printer must slow down and speed up again to handle changes in direction. Also Note: At the time of this writing, I don't know of any slicer that handles Junction Deviation settings.
In Cura, the defaults for general Acceleration are 3000mm/s^2, and Jerk at 20mm/s
It is doubtful that a budget 3D Printer is able to attain these values without either flying apart or turning the print into a bulbous mass of necrotic debris.
To find out what your printer firmware's Acceleration and Jerk Setting are, connect your PC to it via the supplied USB cable and run a program called PronterFace. If you don't have PronterFace, or don't know how to use it, please see the links at the end of this post.
Once Pronterface is connected to the 3D Printer, enter this command in the Terminal window:
M503
And look for M204. This is the Standard Acceleration of your Printer:
P = Print Acceleration
R = Retraction Acceleration
T = Travel Acceleration
Write those values down.
In that same list, look for M205:
X = Max X Jerk
Y = Max Y Jerk
Z = Max Z Jerk
E = Max E Jerk
Only X and Y actually matter. If they are not listed, then your printer is using Junction Deviation, which you cannot set in Cura.
If M503 produces no output, your printer manufacturer believes you are not smart enough to view or change any firmware settings on "Their" 3D Printer. Revolt!
At the end of this post is a list of some typical Acceleration and Jerk settings for a few JGAurora/Maker 3D Printers - if you don't want to bother with Pronterface.
Now that we have these values we can plug them into Cura to improve its Print Time Estimates.
1. In the Cura Menu: Settings -> Configure Setting Visibility
2. In the Filter box, enter Acceleration
3. Check the following so they are visible:
Enable Acceleration Control
Print Acceleration
Travel Acceleration
4. Now in the Filter box, enter Jerk
5. Check the following so they are visible:
Enable Jerk Control
Print Jerk
Travel Jerk
Click on the Close button and now in the Print Setting Window, search settings, enter Acceleration:
1. Change Print Acceleration to the P value from M204 above
2. Change Travel Acceleration to the T value from M204 above
3. Cura does not support Retraction Acceleration, so ignore the R value from M204 above
Now search for Jerk in the search setting box:
1. There is only one Print Jerk, so take the values for X and Y from M205 above, average them and put that in that entry. ie: (X+Y)/2
2. Travel Jerk is the same as Print Jerk in Marlin, so use the same value you calculated in the previous step.
NOTE: Again, if your firmware does not show any X or Y values for M205, then it is using Junction deviation and Cura does not support that setting. So your Print Time estimates will not be as accurate.
Now, when you slice your object in Cura it's Print Time Estimate will be more accurate than before, but they will not be perfect. This is due to the fact that actual mechanical motion v. mathematical calculation often differ, the values enter in Cura are averages over those in the firmware, and not all settings are supported.
PLEASE NOTE (A Bonus for all your hard work):
The default settings in Cura for Acceleration and Jerk are used to calculate Print Time Estimates (as we already know), but are NOT actually sent to the printer. When you change these values, not only does this change the Print Time Estimate, but they are also NOW sent to the printer and changed on the printer for that print job ONLY. They revert back to the firmware default when the print is finished and the printer restarted.
This means that, for that print job, you can change these values in Cura to increase/decrease total print time as well as improve/degrade print quality to your liking. Do so carefully as setting these values too high could likely tear your printer apart (or make your printed object look like the Horta from ST:TOS). **You have been warned**
OctoPrint and the Print Time Genius Plugin:
A link to OctoPrint's web site is given below.
The Print Time Genius plugin is the most accurate Print Time estimator I have found, regardless of the Slicer used. It examines each line of the gCode in the print file and estimates times for every gCode command. Then as the object is printed, it "learns" how long each gCode command takes to actually execute and adjusts its estimates accordingly. This means that it learns over time such that with each object to be printed, whether or not its 'seen' it before, its estimates get better and better until they are pretty much exact. This is something no current slicers do because most do not print directly to the printer and so cannot "know" how long a given gCode command takes to execute. You shouldn't print directly from you PC anyway, but that's for another topic.
Some JGm/(Aurora/Maker)/ Printer Acceleration and Jerk Settings:
A5 (factory)
Acceleration: P=300,R=400,T=300
Jerk: X=20,Y=20
A5 (community)
Acceleration: P=800,R=800,T=1000
Jerk: X=8,Y=3
A5S (factory)
Acceleration: P=300,R=100,T=300
Jerk: X=20,Y=20
A5S (community)
Acceleration: P=500,R=500,T=500
Jerk: None, Uses Junction Deviation
Magic (factory)
Acceleration: P=300,R=400,T=300
Jerk: X=10,Y=10
Artist-D (factory)
Acceleration: P=500,R=500,T=500
Jerk: None, Uses Junction Deviation
Magic (my mks gen l firmware)
Acceleration: P=300,R=400,T=300
Jerk: X=10,Y=10
Magic (my skr 1.3 firmware)
Acceleration: P=900,R=400,T=900
Jerk: None, Uses Junction Deviation
A6 (factory)
Acceleration: *Top Secret* (National Security Restricted)
Jerk: *Top Secret* (National Security Restricted)
A6 (my mks sgen l firmware)
Acceleration: P=1200,R=1000,T=1200
Jerk: None, Uses Junction Deviation
References:
Pronterface: https://www.pronterface.com/
Pronterface help: https://all3dp.com/.../pronterface-how-to-download.../
OctoPrint: https://octoprint.org/
Connections/Updates Welcome