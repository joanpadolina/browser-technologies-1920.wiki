# Introduction

The case I choose follows:
> I want to design my own nerdy-t-shirt-text and be able to print, save and next time I visit the site it's there where I left off.

## Concept 
When you visit the application the user has control on how to design his or her t-shirt. The app uses a form based to get the input from the user.
This project is gonna be html css based first and if that works, javascript would be use to enhance the features provided. 

## Problem

For this case the problem can be that the application need to rely on javascript to get data and render them for the user. For the form that has to be filled in you can't use localStorage to temporarily save it, this too is disabled then. The data need to be store somewhere for user the create and update but shouldn't be to time consuming. Creating and login in to an account just for designing a T-shirt is a step to far. So it has to be something else. 

## [Read how I solved this problem](https://github.com/joanpadolina/browser-technologies-1920/wiki/Layering)

## Sketch 1

In the following sketch I've drawn a step-by-step flow how I see the app come together.

__HTML // functional, reliable layer__

First would be a basic form-base that gathers all the information for the custom shirt. The focus lies on the semantic HTML so every device can reach the endpoint, making a shirt of their choice.

__CSS // usable layer__

would give the user more feedback during the setup of the design. This can be by showing the options in a more UX/UI friendly design. Showing the colours they can pick and the overal look and feel of the application.
Note that some devices like an android phone wont be able to use some of the psudeo classes such as hover. Don't depend entirely on this psuedo or some interaction would be missed. 


__Javascript // enhanced layer__

Is gonna enhance the application by adding a real-time event. User can see what's being change and give a beter feedback. This way it's easier to manage more design ideas for the shirt.

![sketch all](https://i.imgur.com/ExxA9tG.jpg)

## More detailed sketch with all the ingredients to make an application. [HTML, CSS, JS]

![sketch 1](https://github.com/joanpadolina/browser-technologies-1920/blob/master/readme%20assets/sketch%201.jpeg)

### Mobile idea sketch

![sketch2](https://github.com/joanpadolina/browser-technologies-1920/blob/master/readme%20assets/sketch2.jpeg)

## Devices test

This project is gonna be tested on different browsers. To get a better grip on browser tech I've chosen to test it with: 
* Chrome

```
Chrome 80 on macOS Catalina 10.15
Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_2) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/80.0.3987.149 Safari/537.36
```

* Brave
```
Chrome 80 on macOS Catalina 10.15
Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_2) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/80.0.3987.149 Safari/537.36
```
* Firefox
```
Firefox 74.0 on macOS Catalina 10.15
Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:74.0) Gecko/20100101 Firefox/74.0
```
* If the outcome is too much a-like, I'll add Safari to the test.
```
Safari 13.0.4 on macOS Catalina 10.15
Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_2) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/13.0.4 Safari/605.1.15
```

For devices:
* Android 
```
Oneplus 3 running on Android 9
mozilla/5.0 (linux; Android 9; ONEPLUS A3003)
AppleWebkit/537.36 (KHTML, like Gecko)
Chrome/80.0.3987.149
Mobile Safari/537.36
```