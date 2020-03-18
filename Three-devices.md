
# Three devices

![ppic1](https://github.com/joanpadolina/browser-technologies-1920/blob/master/readme%20assets/pic.jpg)
![pic2](https://github.com/joanpadolina/browser-technologies-1920/blob/master/readme%20assets/pic1.jpg)

## iPod

```
//whichbrowser.net

- Safari
- ios 6.1.6
- Mozilla/5.0 (Ipod, CPU OS 6_1_6 like Mac OS X)
- AppleWebkit/536.26 (KHTML, like Gecko)
- Version/6.0 Mobile/10B500 Safari/8536.25
```

The OBA webapp for childrens has no functionalities if browsing through an old iPod. There is no Javascript enabled so images and content wouldn't load. The API is therefor not usable via an ipod. 
The form however is being loaded but the next page wont load. There is a lot of javascript going on and this will not work. 
The input search has an auto zoom if clicked. This will make everything a lot bigger.

**Tips and Tricks**

Because the oba app depends on Javascript the page won't render any data. This because of the new method of fetching through Javascript. Some older browser don't detect newer methods. A work-a-round of this problem can be to fetch the api through the server. So the data can be rendered client-side.

For the css it's probably the same problem. The key here is to use semantic html to give the user at least the feedback they expect. So if for the forms, show it underneath easy fieldset and don't create javascript activated keys as a progressive disclosures. 



## iPad mini

```
//whichbrowser.net

- Safari
- ios 9.3.5
- Mozilla/5.0 (iPad; CPU OS 9_3_5 like Mac OS X)
- AppleWebkit/601.1.46 (KHTML, like Gecko)
- Version/9.0 Mobile/13g36 Safari/601.1

```

The ipad mini will load the css but no javascript. So the API won't work because of the fetch. The form has more styling than the ipod but to make an assignment through the app is also not possible.


## LG Nexus

```
//whichbrowser.net

- Chrome 75
- android 6.0.1
- Mozilla/5.0 (Linux; Android 6.0.1; Nexus 5)
- AppleWebkit/537.36 (KHTML, like Gecko)
- Chrome/75.0.3770.143 Mobile Safari/537.36

```

The LG is the most recent device so everything will work including the css styling and the javascript.
Data is working and the search through the api is also enabled.
