# Why
SoundCloud only allows third party apps to stream 15000 songs/day. This is a real bummer when you want to build an application such as this one. By using your clientId from the browser in the app, we can allow you to stream unlimited amount of tracks.

# How
I have created a chrome extension which intercepts your clientId from the browser and sends it to the desktop app. But you can also copy it manually by searching for the clientId in the network tab when inspecting the soundcloud.com page in your browser.

## Using the chrome extension

### Installation
Navigate to the chrome store and download the [chrome extension](https://chrome.google.com/webstore/detail/auryo/ljfolgjlhbgafcjlhmikfkhnjncfjlme). Just click on **Add to chrome** to install this extension. (Your browser needs to support Chrome extensions)

### Usage
The process is straight forward. Click on the extension icon in the top right of your browser. This will tell you to navigate to [soundcloud.com](https://soundcloud.com).

![chrome extension icon](https://github.com/Superjo149/auryo/blob/5f44a555b8ef26d8c025529bbf3e47af7a0a9abd/.github/chrome-ext-icon.png?raw=true)

When you are on [soundcloud.com](https://soundcloud.com), re-open the extension and wait until it found the clientId. Click *Launch Auryo* and it will add the clientId to the app.

![auryo chrome extension clientId found](https://lh3.googleusercontent.com/DSDPYK3mJvM6GCt29JN08ibHtSrXkj6zZ_B3LxWriQOwlRsOLNkAo7KWttRE2dQIktzv0nnS2g=w640-h400-e365)

