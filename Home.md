##Pokedexer - Wiki (UNDER CONSTRUCTIONS)
This software will give you a huge list of pokemon nearby and their coordinates.
<br>
<h2><a name="Requirements">Requirements</a></h2>
[Java JDK - Website](http://www.oracle.com/technetwork/java/javase/downloads/index.html)<br>
Java files runs in a virtual environment. I made this software in java so it could run on multiple platforms(Windows, Mac, Linux).
<br/>
<hr/>
<h2><a name="Settings">Settings</a></h2>
I can't really provide any settings. But i'll make a fast explanation on how to set it up.
<h4>URL</h4>
https://yourUrlHere.com/someMaps.php?map=VAR1,VAR2,VAR3,VAR4<br>
should be pretty self explanatory.<br>
VAR1 -> Start Position in Latitude. <br>
VAR2 -> Start Position in Longitude.<br>
VAR3 -> End Position in Latitude. <br>
VAR4 -> End Position in Longitude. <br>
Those are varaibles! Pokedexer will plug in the values by itself. Check formula part at the bottom if you want to know how it works.<br> 

<h4>startLatitude & startLongitude</h4>
This is pretty obvious. It's the coordinates where you want to start scanning. You can find coordinates on [Google Maps](https://www.google.no/maps/place/New+York,+NY,+USA/@40.70583,-74.258883,10z/). When you right click on a random spot the menu will show "What's Here". Coordinates then will look like for example 40.786462, -73.877795. Here 40.786462 = Latitude, and -73.877795 longitude(The first one latitude second longitude).
<h4>Move in Latitude & Move in Longitude</h4>
Depending on which site you're scanning the size of the scan window might change. For example, when you a look at a map in google maps it shows you a snippet of the whole world. It's the viewable rectangle you're currently seeing that is interesting. The top left corner of what you see on google maps is the coordinates from the start position. The bottom right are the end position. Example: start postition 40.8540797,-74.1761319  end position 40.749389, -73.907258. If you plot both of those coordinates on google map you will see that their not far from each other. Now to get the Move in Latitude you have to do this:<br>
Move in Latitude = (Start position latitude) - (End position latitude)<br>
Move in Longitude = (End position longitude) - (Start position longitude)<br>
example:<br>
Move in Latitude = 40.8540797 - 40.749389 = 0.1046907<br>
Move in Longitude = -73.907258+74.1761319 = 0.2688739<br>
As you can see I choose a very small sample size. It all depends on what sample size the host website allows.
(note I might remove this in future builds)

<h4>regexPokemonName & regexLatitude & regexLongitude</h4>
When this program enters a website it downloads the whole page as text. And then filters out the text by the appropriate regex. Some good resources for finding proper regex:<br>
https://regex101.com/<br>
http://regexone.com/<br>
Just past in the whole website into regex101 and try to create the regex in the text field at the top. Good luck :)
<h4>stepLatitude & stepLongitude</h4>
It's how far you want to go. What it means is how many samples you want it to take in latitude and longitude.
Keep this small (2 to 6). The more samples you take the more you have to wait.


<h4>Formula</h4>
How URL formula works:<br>
VAR1+((Move in Latitiude)\*(Steps in latitude))<br>
VAR2+((Move in Longitude)\*(Steps in longitude))<br>
this will run in two for loops. Where steps will be incremented by one.
<hr/>