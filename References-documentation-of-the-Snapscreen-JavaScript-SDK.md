## SnapViewController
A controller which manages state of the snap component.
### Functions
 * appendTo(target)
 Appends the snap component to the DOM element passed as target to this function.
 * isUsed()
 Returns true if the snap component is already appended to the DOM element and false otherwise.
 * dispose()
 Removes the snap component from its parent DOM element and release the camera.
 * createSnapButton()
 Creates a [snap button](#snapbutton) which activates the snap component when user clicks on it.

## Navigator
An interface which describe user navigation behavior between the snap component and the wrapping application.
### Functions
 * navigateToComponent(snapViewController)
 Called by the [controller](#snapviewcontroller) when the snap component should be shown.
 * navigateToResults(snapViewController, resultData)
 Called by the [controller](#snapviewcontroller) when snap component receive a result data and it should be shown.
 The snap component should be disposed to release the camera while user watch the results.

## SnapButton
A button which is used to activate the snap component when user clicks on it.
### Functions
 * appendTo(target)
 Appends the button to the DOM element passed as target to this function.
 * dispose();
 Removes the button from its parent DOM element.

## SnapscreenKit.tvSnapViewController
Initialize controller which allow to make search TV programmes via camera. 
### Arguments
options - a collection of initialization parameters that control the setup of the controller.

 * onResults - a function which handles results of the TV search. The result data passed 
 as the first argument of the function and has the following structure:
```javascript
 {
   requestUuid: string (UUID),
   resultEntries: [
     {
       tvChannel: {
         id: number (long),
         code: string, 
         name: string,
         homepage: string (url),
         _links: {
           self: {
             href: string (url)
           },
           logo: {
             href: string (url)
           }
         }
       },
       timestampRef: number (long)
       score: number (double),
     },
   ]
 }
```
 * onNoResults - a function which handles situation when the TV search found no results.
 * onError - a function which handles the situation when an error happened with the TV search. 
 The error details passed as first argument of the function.
 * withoutTutorial - a flag when it set then quick tutorial will not be displayed for a user on the first launch.
 * navigator - an object which define a [behavior](#navigator) for how to show and to hide the snap component.
 If it is not set the default behavior will be used. It shows the component in a modal window which covers full view port.

### Return
An instance of the controller object.

## SnapscreenKit.adsSnapViewController
Initialize [controller](#snapviewcontroller) which allows to make advertisement search via camera.
### Arguments
options - a collection of initialization parameters that control the setup of the controller.

 * onResults - a function which handles results of the advertisements search. The result data passed 
 as the first argument of the function and has the following structure:
```javascript
 {
   requestUuid: string (UUID),
   resultEntries: [
     {
       advertisement: {
         id: number (long),
         title: string,
         description: string,
         landingPageUrl: string,
         duration: number (long)
       },
       timestampRef: number (long)
       score: number (double),
     }
   ]
 }
```
 * onNoResults - a function which handles situation when no advertisement found.
 * onError - a function which handles the situation when an error happened with the advertisement search. 
 The error details passed as first argument of the function.
 * withoutTutorial - a flag when it set then quick tutorial will not be displayed for a user on the first launch.
 * navigator - an object which define a [behavior](#navigator) for how to show and to hide the snap component.
 If it is not set the default behavior will be used. It shows the component in a modal window which covers full view port.

### Return
An instance of the [controller](#snapviewcontroller) object.

## SnapscreenKit.accessTokenHolder
An OAuth2 access token holder and manager.
### Functions
 * accessToken(token)
 Sets OAuth2 access token object. If no arguments given then returns the current access token.
 * refreshTokenCallback(callback)
 Sets callback function which should refresh the OAuth2 token when it expired.
```javascript
     SnapscreenKit.accessTokenHolder.refreshTokenCallback(function(accessTokenSetter) {
        //load fresh access token here
        accessTokenSetter(freshAccessToken);
     })
```
 If no arguments given then returns the current refresh token callback.
 * isTokenExpired()
 Checks that the current token is expired or not.
 
## SnapscreenKit.webSearchService
Allows to search a TV channel related content over the internet.
### Functions
 * searchSites(term, locale, tvChannelCode, timestampRef, pageNumber, pageSize, result, error)
 Searches web sites.
#### Arguments
    * term - a term for which should be performed WEB search.
    * locale - the current locale of a user (ISO 639 alpha-2 or alpha-3 string).
    * tvChannelCode - the code of a TV channel which given by the result of a TV search.
    * timestampRef - a timestamp represents a time context of a web search.
    * pageNumber - the number of a page in paginated result.
    * pageSize - the size of a page in paginated result.
    * result - a function which handles the search result as its first argument.
     Results of web search is provided in the following format:
    ```javascript
    {
      content: {
        type: string,
        uuid: string,
        requestUUID: string,
        visitUrl: string,
        title: string,
        description: string,
        url: string
      },
      pageInfo: {
        size: number,
        totalElements: number,
        totalPage: number,
        number: number
      }
    }
    ```
    * error - a function which handles an error.
 * searchImages(term, locale, tvChannelCode, timestampRef, pageNumber, pageSize, result, error)
 Searches images.
#### Arguments
    * term - a term for which should be performed WEB search.
    * locale - the current locale of a user (ISO 639 alpha-2 or alpha-3 string).
    * tvChannelCode - the code of a TV channel which given by the result of a TV search.
    * timestampRef - a timestamp represents a time context of a web search.
    * pageNumber - the number of a page in paginated result.
    * pageSize - the size of a page in paginated result.
    * result - a function which handles the search result as its first argument.
     Results of web search is provided in the following format:
    ```javascript
    {
      content: {
        type: string,
        uuid: string,
        requestUUID: string,
        visitUrl: string,
        title: string,
        description: string,
        url: string,
        thumbnailUrl: string,
        thumbnailSize: {
          width: number,
          height: number
        },
        sourceUrl: string,
        size: {
          width: number,
          height: number
        }
      },
      pageInfo: {
        size: number,
        totalElements: number,
        totalPage: number,
        number: number
      }
    }
    ```
    * error - a function which handles an error.
 * searchVideos(term, locale, tvChannelCode, timestampRef, pageNumber, pageSize, result, error)
 Searches videos.
#### Arguments
    * term - a term for which should be performed WEB search.
    * locale - the current locale of a user (ISO 639 alpha-2 or alpha-3 string).
    * tvChannelCode - the code of a TV channel which given by the result of a TV search.
    * timestampRef - a timestamp represents a time context of a web search.
    * pageNumber - the number of a page in paginated result.
    * pageSize - the size of a page in paginated result.
    * result - a function which handles the search result as its first argument.
     Results of web search is provided in the following format:
    ```javascript
    {
      content: {
        type: string,
        uuid: string,
        requestUUID: string,
        visitUrl: string,
        title: string,
        description: string,
        url: string,
        duration: number,
        thumbnailUrl: string,
        thumbnailSize: {
         width: number,
          height: number
        }
      },
      pageInfo: {
        size: number,
        totalElements: number,
        totalPage: number,
        number: number
      }
    }
    ```
    * error - a function which handles an error.
## SnapscreenKit.countryCode
A function sets 2-alpha country code to filter TV search results.

## SnapscreenKit.loggingHandler
A function sets a logging handler for SDK. The handler is a set of optional functions:
 * logFatal - handles fatal error messages.
 * logError - handles normal error messages.
 * logWarn - handles warning messages.
 * logInfo - handles info messages.
 * logDebug - handles debug messages.
 * logVerbose - handles verbose messages.
