This is a description of the thoughts behind the setup of the codebase for version 1.

# The 3 parts

As with any Chrome extension, Lyra is constructed of 3 main parts: **Background**, **Popup**, and **Content Script**. Because of this, each one has its own folder in the `src/` folder.

Background serves as the backend, while the Popup and the Content Script are the user facing components. Content Script and Popup will be requesting from and delivering to Background.

## Background

The Background is encrypting and storing sensitive user information and also making requests to Horizon. The idea is for Content Script and Popup to have access a simple Promise-based API to get the data they need, much like a traditional RESTful API. The user facing components can call a method like `createAccount` and simply return the data needed; Background will handle the work of creating, funding, and encrypting the account. Another bonus to this type of structure is that sensitive data can be stored in a more secure way. Private keys, for example, will never available to the client.

## Message Listener

Chrome extensions have a built in "message listener" that is structured much like a DOM event listener. Messages are sent to Background using `chrome.runtime.sendMessage()`. Content Script and Popup both are able to directly send messages to Background as they are inside the extension. Any entities outside of these 2 cannot send messages to our Background **directly**, a distinction we will explore later.

A message sent by `chrome.runtime.sendMessage()` takes the message to be sent as the first param and the response from background as the second. In Background, all of these messages are caught by `chrome.runtime.onMessage.addListener`, which must know how to properly handle each distinct message it receives. To distinguish between, say, a message requesting to create account versus a message requesting to sign a transaction, every message is required to have a `type`. The message `type` is a string, and works similar to an Action type in Redux. Also similar to Redux Actions, we save all types as constants in the Background folder. In "message listener", we are now able to check the type of the request, and then react accordingly, similar to a reducer.

The message listener returns a function that has a param called `sendResponse`. Once we finish with whatever action we are completing, we call this function with the data we need to return to the user. This response is handed back to `chrome.runtime.sendMessage()`. We wrap `sendMessage` in a Promise and resolve using the response.

## What is stored in Background

There are 4 things stored in Background: encrypted wallet, wallet key ID, application state, and url allow list.

The wallet is created during onboarding when the UI calls `loadAccount 

* The Popup is the UI with which the end user will be interacting, separating all UI concerns into one folder. This is structured as a traditional React/Redux app, hydrating the store from the Background. Any view the end user interacts with (from onboarding, to account status, to interstitial screens to confirm a website's access to Lyra data) are all stored here. This allows for ease of sharing styles and Redux store. On page load, we call `loadAccount` to get the current data about the user from Background and hydrate the store.

We use react-router to show appropriate views while maintaining one store throughout. Several routes 
