## Control
A Control experience is an empty script:
```
//this is empty
```

## CSS modifications
Simply write the desired CSS via document.write().In this example, I'm hiding all elements with a class of some-class:
```
document.write("<style>.some-class { display:none !important; }</style>");
```

## Alternate pages
To test a completely different version of a page, create the new page (on a new URL path) and perform a redirect. For example, if you want to test a redesign of a page with url of **/original-page**:

    Create a new page with a url of, e.g., **/alternate-page**.
    Create a condition for the test to only run on **/original-page**.
    Create the following redirect experience:
```
window.location.replace('/alternate-page');
document.write("<style>html { display:none !important; }</style>");
```
The `<html>` element is set to `display:none` to prevent flickering of the original page, since `window.location.replace()` does not immediately stop rendering of the original page. I am using `window.location.replace()` instead of `window.location =` to eliminate the original page from the browser history.

## Modify a link location
Because experience and condition scripts are written into `<head>`, the DOM for the page has not yet been constructed by the time these scripts execute. So any modifications to the DOM need to wait for the `DOMContentLoaded` event to fire. In this example, I'm finding all links to `/original-location` and replacing with links to `/new-location`: 
```
document.addEventListener("DOMContentLoaded", function(event) {
  jQuery('a[href="/original-location"]').attr('href','/new-location');
});
```
This script assumes we are loading jQuery on the page. Note that [the DOMContentLoaded event is not supported by IE8 and below](https://developer.mozilla.org/en-US/docs/Web/Events/DOMContentLoaded), so if that is a concern, you could include the condition to exclude IE8 and below. Also note that we don't need to protect against test flicker because the link location is not visible.

## Modify text of an element on the page
For example, change the text of an element with an id of some-element:
```
document.write("<style>#some-element{ visibility:hidden; }</style>");
document.addEventListener("DOMContentLoaded", function(event) { 
  jQuery('#some-element').text('New Text');
  jQuery('#some-element').css('visibility','visible');
});
```
In this case, to eliminate flicker of the original text, we first make the button invisible, then on DOMContentLoaded we change the text of the button and make it visible again. See the example above for a discussion of DOMContentLoaded and jQuery.

## Arbitrary html replacements:
The same method as just above is used, except `.text()` is replaced by `.html()`. For example, if I want to replace the html inside of a section that has an id of some-section with a new html string:
```
document.write("<style> #some-section{ visibility:hidden; }</style>");
document.addEventListener("DOMContentLoaded", function(event) { 
  jQuery('#some-section').html('<div><p>Example Replacement.</p></div>');
  jQuery('#some-section').css('visibility','visible');
});
```
For large html/CSS changes, I open up chrome inspector and make the changes directly in the html on the Elements tab (writing styles inline), then when the modifications are complete, I copy the html to a text editor, replace new lines with spaces, and then copy and paste the new html into the script.

