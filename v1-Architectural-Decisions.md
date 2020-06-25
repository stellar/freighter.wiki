This is a description of the thoughts behind the setup of the codebase for version 1.

# The 3 parts

As with any Chrome extension, Lyra is constructed of 3 main parts: **Background**, **Popup**, and **Content Script**. Because of this, each one has its own folder in the `src/` folder.

Background serves as the backend, while the Popup and the Content Script are the user facing components. Content Script and Popup will be requesting from and delivering to Background.

## Background

The Background is encrypting and storing sensitive user information and also making requests to Horizon. The idea is for Content Script and Popup to have access a simple Promise-based API to get the data they need, much like a traditional RESTful API. The user facing components can call a method like `createAccount` and simply return the data needed; Background will handle the work of creating, funding, and encrypting the account. Another bonus to this type of structure is that sensitive data can be stored in a more secure way. Private keys, for example, will never available to the client.

## Message Listener

Chrome extensions have a built in "message listener" that is structured much like a DOM event listener.

There are 4 things stored in Background: encrypted wallet, wallet key ID, application state, and url allow list.

The wallet is created during onboarding when the UI calls `loadAccount 

* The Popup is the UI with which the end user will be interacting, separating all UI concerns into one folder. This is structured as a traditional React/Redux app, hydrating the store from the Background. Any view the end user interacts with (from onboarding, to account status, to interstitial screens to confirm a website's access to Lyra data) are all stored here. This allows for ease of sharing styles and Redux store. On page load, we call `loadAccount` to get the current data about the user from Background and hydrate the store.

We use react-router to show appropriate views while maintaining one store throughout. Several routes 
