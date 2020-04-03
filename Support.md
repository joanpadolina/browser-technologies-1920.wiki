# Table of Contents
1. [Browsers](#browsers)
1. [Styling](#css)
1. [AddEvent](#js)
1. [Screenreader](#screenreader)
1. [Colorblind](#colorblindness)
1. [Conclusion](#conclusion)

## Introduction

This subject covers the pains and gain while styling and enhancing the T-shirt application. 



## Browsers 

This project is gonna be tested on different browsers. To get a better grip on browser tech I've chosen to test it with: 
* Chrome

```
Chrome 80 on macOS Catalina 10.15
Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_2) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/80.0.3987.149 Safari/537.36
```

* Firefox
```
Firefox 74.0 on macOS Catalina 10.15
Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:74.0) Gecko/20100101 Firefox/74.0
```
* Internet Explorer
```
Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36 Edge/16.16299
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

## CSS
![Imgur](https://i.imgur.com/u7yX2bz.png)
The main problem with the accessibility  were incorrectly use of label. Some of the inputs didn't have a label so main reason you should always use label are for the screen readers. 
The other problem it came across are contrast difference between background and text content. Also this was a choice to leave the colourful button to a more dimmed background so the text would pop more.

### Bad
![Imgur](https://i.imgur.com/iw6Tjhs.png)

### Better
![Imgur](https://i.imgur.com/nNEdavW.png)

For extra contrast I've added a stroke incase the background for some reason bugged or changed by the user:

```css
@supports (-webkit-text-stroke: 1px black) {
    label,legend {
      -webkit-text-stroke: .1px white;
      -webkit-text-fill-color: black;
    }
  }
```


```css
width:auto;
```
For this my goal is to make the outer part of a button fit the content. However, Edge doesn't support this because it extends te min-max-width. So what you get is a full width button.
It got fixed if you hardcoded a size in the width.
![Imgur](https://i.imgur.com/STD1FkH.png)
```css
text-align:center;
```
For the form the alignment for the legend got in trouble when viewing in Firefox. Somehow it didn't center as simple as I thought it would be.
To fix this all you can do is use:
`margin-left:auto;
margin-right:auto;`
![Imgur](https://i.imgur.com/QPjUwi3.png)

## JS
Because this project uses some event handlers like `addEventListeners` IE8 or older won't support this. Instead they support `attachEvent`.

```js
if (document.addEventListener) {
    text.addEventListener('input', () => {
        h2.innerHTML = text.value
    })
} else if (document.attachEvent) {
    text.attachEvent('onchange', () => {
        h2.innerHTML = text.value
    })
}
```

The only down-side is knowing if this is working. I'm not able to test the older version of windows IE. I know for fact after reading some stackoverflow tutorials that if you have and 'click' in you event, this has to be change to `onclick` with attachEvent. While `input` and `change` are practically the same I figured `onchange` is the best practice in my case


## Screen Reader

Screen readers are a pain to control if you don't know how to navigate through the page.
What stands out the most from the test that there is a lot of repeating content. In this case are the Radio-button a little to much. 
If you could close your eyes and try to navigate it's hard to find which of the labels you're clicking on. Because of the setup of the code giving de radio button a value and the label with the same value you get the same text twice. Also the styling is depending on the label to be clicked on. 

![Imgur](https://i.imgur.com/CQqfOdP.png)

But overal, some information are correctly given, which tells the HTML is somewhat semantic.


## Colorblindness

For the color blindness test I've run the application through the website and it shows what people see with other viewing. The colours used are pretty useless if you have red/green color blindness. But then again you are suppose to see colours. So the contrast plays a roll here. Which I've edited when I've run Audit in chrome through the site. It did pay off eventually.

![color1](https://i.imgur.com/8hZma0K.png)

The grayscale i a little harder to see but you definitely see a difference between the back and the text content. Although the the logo's of the heroes are unreadable right now. But thank god for the label.

I was considering to remove the label text to only show the icons but I'm glad I didn't go through with it.

![color2](https://i.imgur.com/88AMQbd.png)

## Conclusion 

The application has his pros and cons. The ways this has to be researched was a lot. Reading in to it, looking if browsers supports things. You were forced to always check if things are supported like, flex or grid or even gradients. But we've come to an era where things are being normalised and most of it is supported by modern browsers and devices. But the older ones are left behind, if you always use modern solutions for modern problems, then for sure some user cannot acces the application. 
So looking back, the styling and things I've used are basics because somehow, you tend to avoid things if a lot of browsers won't support them, yet or never. 

The hard part is creating a website friendly for blind users. This has to be so detailed and semantic because they depend on this. I still don't understand how the even navigate through the pages and to listen carefully what the voice is telling you. When I tried this, I really couldn't understand what for the command, which is why I got stuck for some time trying to navigate on my own page.

So in the end, think think think. What are you making? For who is it and what is their goal.
Set up the basic, make it work first before styling and adding some enhancement.

