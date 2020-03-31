# Introduction

```
You are using Edge 16 on Windows 10
Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36 Edge/16.16299
```

## CSS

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


## Javascript

### - • AddEventListener

## Screen Reader
![Imgur](https://i.imgur.com/CQqfOdP.png)

Screen readers are a pain to control if you don't know how to navigate through the page.
What stand out the most from the test that there is a lot of repeating content. In this case are the Radio-button a little to much. 
If you could close your eyes and try to navigate it's hard to find which of the labels you're clicking on. Because of the setup of the code giving de radio button a value and the label with the same value you get the same text twice. Also the styling is depending on the label to be clicked on. 
