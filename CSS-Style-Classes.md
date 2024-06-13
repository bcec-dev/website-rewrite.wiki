* We added custom style classes in style.css
* All custom style classes name has **bcec-** as prefix
* For how to edit the style.css, please refer to https://github.com/bcec-dev/website-rewrite/wiki/Add-css-style-to-style.css

Here are the css classes we added:

```
/*
 * Style for button text
 */
.bcec-no-word-break {
  .wp-element-button {
	word-break: keep-all;
  }
}

/*
 * Style for making the anchor link inside the cover block 
 * cover the the whole block
 */ 
.bcec-full-link a:after {
  display:block;
  position:absolute;
  left:0;
  top:0;
  width:100%;
  height:100%;
  content:'';
}
```



