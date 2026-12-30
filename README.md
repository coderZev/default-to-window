# Default-To-Window

### Windows by default. Tabs when you want them.

A lightweight Google Chrome extension that opens new links in separate windows by default, while respecting explicit requests to open links in new tabs.

**Default-To-Window** is based on [new-tab-new-window](https://github.com/ozami/new-tab-new-window), but changes its fundamental behavior.

The original extension always converts a newly opened tab into a separate window. Default-To-Window takes a different approach: it assumes you prefer a new window unless you specifically request a new tab.

## How It Works

The behavior is simple:

- **Open a link normally:** It opens in a new window.
- **Select "Open link in new tab":** It opens in a new tab instead.

In other words, windows are the default, but tabs remain available whenever you explicitly choose them.

## Installation

Default-To-Window is currently distributed through GitHub and has not been published in the Chrome Web Store.

To install:

1. Download the repository by clicking the green **Code** button above and selecting **Download ZIP**.
2. Extract the downloaded ZIP file to a folder on your computer.
3. Open Google Chrome and navigate to `chrome://extensions`.
4. Turn on **Developer mode** using the switch in the upper-right corner.
5. Click **Load unpacked**.
6. Select the extracted folder containing `manifest.json`.

The extension should now be installed and active.

## Browser Compatibility

Developed and tested with Google Chrome.

Compatibility with other browsers has not been tested.

## Acknowledgments

Default-To-Window is a fork of [new-tab-new-window](https://github.com/ozami/new-tab-new-window), originally created by [ozami](https://github.com/ozami).

The original project provided the starting point for this extension. Default-To-Window modifies its behavior to distinguish between default link-opening actions and explicit requests to open a new tab.

Credit and acknowledgment are given to the original developer.

## Feedback

Suggestions, bug reports, and feedback are welcome. Please use the GitHub Issues section of this repository.

---

**Default-To-Window**  
A logical way to browse with windows and tabs.
