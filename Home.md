# Log Reader
Make plain text more readable in browser.

## Install on Chrome
Search "LogReader" in [chrome web store](https://chrome.google.com/webstore/category/extensions), or:

> ### Install latest version on Chrome with developer mode
> 1. Download package from [**here**](https://github.com/LabMemNo003/LogReader/releases) and unzip it.
> 2. Navigate to `chrome://extensions` in your browser.
> 3. Check the box next to **Developer Mode**.
> 4. Click **Load Unpacked Extension** and select **Log Reader**'s directory.

## Install on Firefox
Search "Log Reader" in [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/), or:

> ### Install latest version on Firefox with debugging mode
> 1. Download package from [**here**](https://github.com/LabMemNo003/LogReader/releases) and unzip it.
> 2. Type `about:debugging` in the Firefox URL bar.
> 3. Click **Load Temporary Add-on** and select any file in **Log Reader**'s directory.  
>    The extension will now be installed, and will stay until you restart Firefox.

## Shortcut
| Shortcut     | Description                                                  |
|:------------:|:------------------------------------------------------------:|
| Ctrl+Shift+F | Switch between original page and processed page. (If the rules haven't triggered, it will automatically trigger the rules at the first time.)

> ### Shortcut not available on Chrome
> This issue can usually happen on Chrome with developer mode. The solution is:
> 1. Navigate to `chrome://extensions/shortcuts` in your browser.
> 2. Manually set the shortcut for **Log Reader**.

## Rules

There are two types of rules in **Log Reader**:
1. **Highlight rules**:  
   Use the given `pattern` to search the matched strings in text, then highlight them with given `color`.  
   If a `hint` is provided, it will show a message near the cursor when you put the cursor on the highlight string.  
   If a `link` is provided, it will attach a link to the highlight string.
2. **Collapse/expand rules**:  
   Use the given `start pattern` and `end pattern` to search the pairs of matched strings in text, then highlight them with given `color`, and collpase the content between each pair of matched strings. If you want to expand the collpased content, just double click the highlighted matched strings.  
   If a `hint` is provided, it will show a message near the cursor when you put the cursor on the highlight string.

> ### More details:  
> 1. It will trigger **Collapse/expand rules** at first, then trigger **Highlight rules**.
> 2. In each type of rules, the rules will be triggered in the order of their indexes.  
>    The rule with smaller index will be trigger earlier.  
>    You can find the index of each rule in **Log Reader**'s options page.
> 3. The string which is matched by a pattern will be separated from the text, so it will not be matched by following rules any more.

## Popup Page

![popup page screenshot](./images/popup.png)

## Options Page

![options page screenshot](./images/options.png)

## Settings
1. [Color Value](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value)
2. [Regular Expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions)

## More info
1. [Chrome extensions guide](https://developer.chrome.com/extensions)
2. [Firefox extensions guide](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Your_first_WebExtension)
