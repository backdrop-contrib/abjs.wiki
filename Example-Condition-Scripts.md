## Global test (all visitors, all pages)
A test with no conditions will run for all visitors on all pages. Alternatively, you can include a condition that simply returns true:
```
return true;
```

## Restrict test to certain pages
For example, only run test on url pathnames that start with /some-path (case insensitive):
```
return /^\/some-path/i.test(window.location.pathname);
```

## Restrict test to certain browsers
For example, do not include Internet Explorer 8 or below in the test:
```
var IE_version = (navigator.userAgent.toLowerCase().indexOf('msie') != -1) ? parseInt(navigator.userAgent.toLowerCase().split('msie')[1]) : false;
return !(IE_version && IE_version < 9);
```