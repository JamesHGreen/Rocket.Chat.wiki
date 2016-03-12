# Incoming WebHook Scripting
With *Scripts* you can point any WebHook to Rocket.Chat and process the request to print customized messages, define the username and avatar of the *user* of the message and change the channel where the message will be posted or you can cancel the request to prevent undesired messages.

## How to create a new Incoming WebHook
* Go to your admin page
* Create a new **Incoming WebHook**
* Select the channel were you will receive the alerts (you can override in messages)
* Set **Script Enabled** to **True**
* Paste your script inside the **Script** field
* Save the integration
* Use the generated **WebHook URL** to POST messages to Rocket.Chat

## Script Details
The script should be in **ES2015 / ECMAScript 6**

The script expects a global class called **Script**, this class will be instantiated just **one** time (on the first execution) and kept in memory

The class should have a method called **process_incoming_request**, this method will be called every time your server receive a new request, will be called with an Object as parameter containing the **request** property.

The **process_incoming_request** method should return an object with a property **content** containing a valid Rocket.Chat message or an object with a property **error** that will be returned as the response of the request in JSON format and status code **400**.

```javascript
/* exported Script */
/* globals console, _, s */

class Script {
  /**
   * @params {object} request
   */
  process_incoming_request({ request }) {
    // request.url.hash
    // request.url.search
    // request.url.query
    // request.url.pathname
    // request.url.path
    // request.url_raw
    // request.url_params
    // request.headers
    // request.user._id
    // request.user.name
    // request.user.username
    // request.content_raw
    // request.content

    // console is a global helper to improve debug
    console.log(request.content);

    /** Global Helpers
     * 
     * console - A normal console instance
     * _       - An underscore instance
     * s       - An underscore string instance
     */

    return {
      text: request.content.text
      // "attachments": [{
      //   "color": "#FF0000",
      //   "author_name": "Rocket.Cat",
      //   "author_link": "https://demo.rocket.chat/direct/rocket.cat",
      //   "author_icon": "https://demo.rocket.chat/avatar/rocket.cat.jpg",
      //   "title": "Rocket.Chat",
      //   "title_link": "https://rocket.chat",
      //   "text": "Rocket.Chat, the best open source chat",
      //   "fields": [{
      //     "title": "Priority",
      //     "value": "High",
      //     "short": false
      //   }],
      //   "image_url": "https://rocket.chat/images/mockup.png",
      //   "thumb_url": "https://rocket.chat/images/mockup.png"
      // }]
    };

    // return {
    //   error: {
    //     success: false,
    //     message: 'Error example'
    //   }
    // };
  }
}
```


# Outgoing WebHook Scripting
With *Scripts* you can process all messages from a channel and change how Rocket.Chat will do the request or cancel the request. You can cancel the request and return a message or just do nothing. You can do another requests inside the script using the global helper **HTTP**.

The response of the request will execute the script too, calling another method so you can process the response as you can do in **Incoming WebHooks**

## How to create a new Outgoing WebHook
* Go to your admin page
* Create a new **Outgoing WebHook**
* Select the channel where you will use the commands and receive the responses
* Put the url you want to call in **URLs**, you can modify this url inside the script
* Set **Script Enabled** to **True**
* Paste your script inside the **Script** field
* Save your integration