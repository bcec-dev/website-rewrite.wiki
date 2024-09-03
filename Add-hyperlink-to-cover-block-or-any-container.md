No longer need this workaround.

The twentig plugin supports hypberlink for the entire cover block.

~~Currently, there is no such option to add hyperlink to the entire cover block, but someone has posted some workaround using css:
[Add a link section for Cover Image Block Settings · Issue #12684 · WordPress/gutenberg](https://github.com/WordPress/gutenberg/issues/12684#issuecomment-1692283078)~~

~~We have added the following style to make hyperlink inside a cover block or a container to cover the whole block:~~
```css
/*
 * Style for making the anchor link inside the cover block 
 * cover the the whole block
 */
.bcec-container-with-link {
  position: relative;
}
.bcec-container-with-link a:after {
  display:block;
  position:absolute;
  left:0;
  top:0;
  width:100%;
  height:100%;
  content:'';
}
``` 
