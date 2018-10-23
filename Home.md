## FAQs

### Init
A modal will show up if this is the first time you interact with PixSat. It will ask you for:
- Language: English or Spanish.
- System of measure: Metric or Imperial
- Resource types : photos or videos
- Results to display : Number of possible results to retrieve from an overflow place by ISS.
- Tracking on init : If app on init, should start tracking ISS position

![User preferences](https://github.com/ezebc182/pixsat/blob/master/docs/imgs/1.PNG)

### First steps
- ISS Satellite is represented with an satellite icon. And both, map and ISS position are centered on screen according ISS last known position.
![fullscreen](https://github.com/ezebc182/pixsat/blob/master/docs/imgs/fullscreen.PNG)

Right-bottom buttons:
There are three buttons that the user can interact to.
* Settings : Open the above settings dialog. Disabled when is tracking.
* Get photos/videos if a current place is different that unknown, if not, it is disabled.
* Play /resume real-time ISS tracking position.

![](https://github.com/ezebc182/pixsat/blob/master/docs/imgs/buttons_noResources.PNG)

Over ISS icon, a dialog that shows:
- **current place**: last flown place or Unknown,
- **latitude**
- **longitude**
- **altitude**
- **velocity**
Last two with their respective measure system. 

![dialog sat](https://github.com/ezebc182/pixsat/blob/master/docs/imgs/sat_unkown.PNG)

### Getting results

When ISS flown over known places, the get photos/videos will turns enabled. Clicking will search in Pixabay resources and if there is any results a snack bar will appear with correspondent message.

![](https://github.com/ezebc182/pixsat/blob/master/docs/imgs/foundResults.PNG)
![](https://github.com/ezebc182/pixsat/blob/master/docs/imgs/seeResults.PNG)

If the user open it, a dialog with the results will appear:

![](https://github.com/ezebc182/pixsat/blob/master/docs/imgs/displayingResults.PNG)

### Searching for already flown places

The app will remember until 10 places where the ISS flown on. And those places, will appear in the sidenav one by one.
If the user click on any, the app will search for photos/videos of that specific place.
![](https://github.com/ezebc182/pixsat/blob/master/docs/imgs/openSidenav.PNG)
![](https://github.com/ezebc182/pixsat/blob/master/docs/imgs/sidenav_noresults.PNG)
![](https://github.com/ezebc182/pixsat/blob/master/docs/imgs/flownOver.PNG)