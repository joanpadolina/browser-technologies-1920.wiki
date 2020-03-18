
# Features

1. Image turned of
1. Custom fonts 
1. Color and Colorblindness
1. Mouse and trackpad
1. Slow internet
1. Javascript turned of
1. Cookies and Local storage turned of

## Feature individual research

### Custom fonts 

* Search the problems

https://css-tricks.com/preventing-the-performance-hit-from-custom-fonts/
 
In the arcticle provided by CSS-tricks they mention that, if a site uses a lot custom fonts, it will load slower. Because it need to be loaded by another library.

 
https://blog.logrocket.com/how-to-use-web-fonts-in-css-a0326f4d6a4d/

Also in this article they mention the more fonts the slower the performce it shall be. But to make your site more recognizable you can use some default fonts like "Roboto".

If a website is using icon fonts this will also be turned of.

 
* How can you test it

To test the custom fonts you can delete the font-family in the inspector.
 
* Find a website with this

There is no significant changes if it's turned of. The website like instagram or facebook will have the default font. But when you use an icon font, this to will dissapear.

* How to solve this

The icon can be an svg or just plain png. Here you won't risk losing the icon if the font is disabled.



### Javascript

* Search the problems
 
https://www.searchenginepeople.com/blog/stats-no-javascript.html 

Aresearch in 2010 showed how many users has turned of javascript whilst visiting the populair website Yahoo!. The website has been visited by many people and the donut diagram shows that only 2% has javascript turn of.

![yahoo](https://github.com/joanpadolina/browser-technologies-1920/blob/master/readme%20assets/yahoo.png)

This would be 200 out of 10.000 visitors. So you'll wonder if it's worth changing for that group of people and why would you change it?
The only thing they are missing are some interaction or functionalities.
 
 
https://gds.blog.gov.uk/2013/10/21/how-many-people-are-missing-out-on-javascript-enhancement/
 

![ukscreen](https://github.com/joanpadolina/browser-technologies-1920/blob/master/readme%20assets/ukscreen.png)

An article from UK is actually almost the same as from the article of 2010. The only difference is the year. This one is released on 2013.

1.1% is 1 out of 93 people from the UK.
 
 
* How to test this

The feature can be turned off using Web Dev tools in chrome. This is a plugin from chrome.

<!-- 
Deze features heb ik uitgezet door de chrome web dev plugin te downloaden en bepaalde css of js elementen uit te zetten.
De feature kan ook niks zonder internet en is dus niet toegankelijk als je slechte verbinding heb. -->
 
* Website without javascript

![weer1](https://github.com/joanpadolina/browser-technologies-1920/blob/master/readme%20assets/weer.png)
![weer2](https://github.com/joanpadolina/browser-technologies-1920/blob/master/readme%20assets/weer2.png)
www.weer.nl

Weather api is being loaded through javascript. If javascript is turned of a lot of information is denied or not loaded. Also images won't load anymore. The downside is mainly of not knowing what weather it will be and where.

* How to fix

Might want to render this api server sided.
I've tested the same with my WAFS assignment and by turning the the javascript of only the client side won't load anymore.

