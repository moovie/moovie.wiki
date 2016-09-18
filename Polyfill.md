## Introduction

Moovie attempts to polyfill native HTML5 media features as much as possible. There are currently two specs that browsers can choose to implement: the [WHATWG](https://whatwg.org/specs/) and the [W3C](https://w3c.github.io/html/). Moovie choose to polyfill the W3C spec as often as possible as it is more stable, more widely supported, and doesn't change as often.

## What is polyfilled?

- The [`<video>`](https://w3c.github.io/html/semantics-embedded-content.html#the-video-element) element.
- The [`<track>`](https://w3c.github.io/html/semantics-embedded-content.html#timed-text-tracks) element.
- The [WebVTT](https://w3c.github.io/webvtt/) format.
- The [fullscreen](https://fullscreen.spec.whatwg.org/#api) API.

## How Moovie polyfills compared to other players.

Most other players will use their own implementations, which is usually only accessible internally to the library. Moovie actually shims the polyfills into the global scope; making the browser think it natively supports the spec.

## Examples

### Fullscreen
For example, to enter fullscreen mode in FireFox 48, you would have to call the prefixed method `mozRequestFullScreen`, yet the fullscreen API defines `requestFullscreen` to enter fullscreen mode.

```javascript
const myEl = document.querySelector('#myEl');

// Enter fullscreen
myEl.mozRequestFullScreen();

```

By simply including Moovie into the page, you can now use the actual spec:

```javascript
const myEl = document.querySelector('#myEl');

// Enter fullscreen
myEl.requestFullscreen();
```

This goes for all methods or properties of the fullscreen API. The implementation at its most basic level, looks something like this:

```javascript
// First, only add if it does not already exist
if (!HTMLElement.prototype.requestFullscreen) {
    // Second, just map the "spec" method to the prefixed method.
    HTMLElement.prototype.requestFullscreen = HTMLElement.prototype.mozRequestFullScreen;
}
```

However, if you want to see the actual implementation, Moovie abstracts this to another [library](https://github.com/neovov/Fullscreen-API-Polyfill) to accomplish this.