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