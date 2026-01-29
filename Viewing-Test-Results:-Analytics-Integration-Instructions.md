This module does not provide an interface for viewing test results. However, you can send test data into whatever analytics platform the website is already using (e.g. Google Analytics, Adobe Analytics, or an in-house analytics system), so experiences can be compared over a range of success criteria available in your analytics interface. Because all the test and experience data for abjs tests is stored in the names and values (respectively) of the test cookies, you can access this data directly in javascript, and then you'll just need to figure out how to send that data via javascript to your analytics platform (see pointers below for the main platforms). You may decide to send the data for each test separately, or you may choose to send all tests and experiences in one string. The following function can be used to concatenate all test cookies together, which should share a common prefix on the cookie name (modify _abCookieStart_ to be equal to the cookie prefix you have on /admin/config/user-interface/abjs/settings):

```
function getTestDataForUser(){
  var returnValue = "";
  var abCookieStart = 'abjs_';
  var abCookieRegExp = new RegExp(abCookieStart+'[^;]*(;|$)','g');
  if (abCookieRegExp.test(document.cookie)) {
    var abCookieMatches = document.cookie.match(abCookieRegExp);
    for(var i = 0; i < abCookieMatches.length; i++){
      var testAndExp = abCookieMatches[i].replace(';','');
      testAndExp = testAndExp.replace(abCookieStart,'');
      returnValue += testAndExp + '|';
    }
  }
  return returnValue;
}
```

This function returns a concatenated string of all the test cookies and values in the form of `t_[test_id]=e_[experience_id]|t_[test_id]=e_[experience_id]|...`, e.g. `t_1=e_3|t_5=e_2|t_7=e_2|`. This string can then be sent to your analytics platform of choice:

## Platform-specific pointers:

Note that the following instructions are merely pointers. Some of this information may be outdated, incorrect, incomplete, or otherwise less-than-ideal. It's always best to base your implementation directly off the platform documentation.

- **Google Analytics with analytics.js**: You can make use of one of your 20 available [custom dimensions](https://developers.google.com/analytics/devguides/collection/analyticsjs/custom-dims-mets), and send the testing data as the value of that dimension for pageviews or events at will. First, you'll need to [configure the dimension on google analytics](https://support.google.com/analytics/answer/2709829?hl=en). Then, to send testing data on pageviews, you can replace your pageview tracking request (ga('send', 'pageview');) with something that looks like this:
```
var testData = getTestDataForUser();
ga('send', 'pageview' {
  'dimension1': testData
});
```
(Make sure this script is loaded after the testing script, and that you've also included the `getTestDataForUser()` function.)

Then, to analyze the data for a specific test, add a Segment to Google Analytics where your dimension contains the test=experience| string of interest, e.g. `t_5=e_2|`. See [this](https://support.google.com/analytics/answer/2709828?hl=en)
for more information.

- **Google Tag Manager (GTM) and Google Analytics:**

[See google instructions for setting custom dimensions in GTM](https://support.google.com/analytics/answer/6164990?hl=en). The dimension could be set equal to a [variable](https://support.google.com/tagmanager/answer/6106899?hl=en), where the `getTestDataForUser()` function above is used as a _custom JavaScript_ variable. See the pointers above for creating segments and viewing the data in google analytics.

- **Adobe Dynamic Tag Manager (DTM) and SiteCatalyst (SC):** To add the data to SC via DTM, add a new Data Element in DTM with the script inside the `getTestDataForUser()` function above. Then, add a Page Rule that fires on Page Bottom which logs the Data Element to a prop and/or evar that you have created in SC. To analyze the test data for a given test in SC, make a new Segment where that prop/evar contains the `test=experience|` string of interest, e.g. `t_5=e_2|`.