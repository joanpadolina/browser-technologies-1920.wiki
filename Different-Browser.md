
# Different browsers

## Chrome

The Basic styling and javascript is working there is no difference in the height of the forms. Other browser will show different styling like safari and brave.


### Image turned of

When image is disabled the structure of the webapp remains stable. There is no difference in the skeleton so this is a good thing. Because the image has a set of width and height the structure is untouched.

![imgof](https://github.com/joanpadolina/browser-technologies-1920/blob/master/readme%20assets/img%20off.png)

The only downside of removing te image is of the ALT tag that is not there. This is a important thing to remember for upcomming assignments.

### Custom fonts 
The app has only one font and this a basic font that every os knows. Which makes the app fast and durable. When turned off there will be no big difference only the fallback of the browser will be shown.


### Color and Colorblindness
![color1](https://github.com/joanpadolina/browser-technologies-1920/blob/master/readme%20assets/colortest1.png)
![color2](https://github.com/joanpadolina/browser-technologies-1920/blob/master/readme%20assets/color2.png)

When testing for color blindness there is no big difference in the contrast. Maybe the search button is a little too dark for some. But this depends on the eyesight it self. For the form it is still readable and you know the difference between the first and the last page.

This test is done through the browser with [Color-blind test]('https://www.toptal.com/designers/colorfilter/').

### Mouse and trackpad

I came across a problem while trying to navigate through the webapp with only the keyboard. Both engine wont let me go to the content and bring me straight back to the browser url.
*seen below*

![firefoxtabs](https://github.com/joanpadolina/browser-technologies-1920/blob/master/readme%20assets/firefoxtabs.gif)

<hr>

**The goal was to be able to read the content and **Brave** did the job which firefox couldn't.**

![bravekeys](https://github.com/joanpadolina/browser-technologies-1920/blob/master/readme%20assets/bravekeys.gif)

When you reached the form page you can only navigate on the first page. The second behind it won't work because of the animation that is set on an element. This can be updated to put a button that says next page. 

**Possible solutions** 

Because of this problem it't not clear but after research I found out it's a Mac os kind of thing. The following links show you how to activate the tab option through websites.
[Firefox MacOS tab navigation](https://stackoverflow.com/questions/11704828/how-to-allow-keyboard-focus-of-links-in-firefox/11713537)


### Slow internet

The API of the OBA doesn't change when the internet slows down. The data will be loaded at a slower rate but you get content relatively fast even on the lowest 3g mode.


### Javascript turned of

![withoutjs](https://github.com/joanpadolina/browser-technologies-1920/blob/master/readme%20assets/withoutjs.png)

The page without javascript is just a page with a background image. The main data fetch is turned of so the data wont be loaded. 

The form is also activated with javascript navigate to the next page. This is not available after switching to js and no js.

To avoid this is, server side rendering is an option you can use.

### Cookies and Local storage turned of

The app uses local storage for making a paperwork. So the form that is filled in will be rendered to a template. And is pretty useless without javascript.



# Reader

When reading the website the voice won't end. The shortcut to stop was hard to find. When the reader is turned on via Mac OS it will also read the notification form slack. Which is a lot information at once
