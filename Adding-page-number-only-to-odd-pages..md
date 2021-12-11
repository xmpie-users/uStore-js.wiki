There are various solutions to this:

1. If you are using InDesign's "facing page" feature, you can use the master page and apply the page number only to the left or right page as required, then apply the master page to the pages that are used for mold pages by uCreate Print.

2. The JavaScript for the Page Numbering Text can use the modulo or remainder operator to return either empty string or the page number text:

```` javascript
if (state.pageIndex % 2 == 0) {
  return state.pageIndex + " of " + state.pageCount;
} else {
  return "";
}
````

3. You can set the Page Numbering Text to show the page number all the time:
```` javascript
return state.pageIndex + " of " + state.pageCount;
}
````
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;And use the Page Numbering Visibility feature to turn on/off the text box that has the page numbering applied.
```` javascript
return (state.pageIndex % 2) == 0;
````