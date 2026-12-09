# Cloudbook Browser extension

This is the GitHub-hosted source for an unpacked Chrome extension. It opens normal websites using your installed desktop Chrome browser, in a dedicated window. It is not a browser engine inside GitHub Pages, or an actual ChromeOS installation.

## Install
1. Download the repository ZIP: https://github.com/levidegrote/cloudbook-os/archive/refs/heads/main.zip
2. Extract the ZIP.
3. In desktop Chrome, open chrome://extensions.
4. Enable Developer mode and choose Load unpacked.
5. Select the extracted cloudbook-os-main/extension folder.
6. Click the Cloudbook Browser extension icon.

## Browse
Enter a website address or search query. Select ChromeOS compatibility test only when you need to test website compatibility. It uses Chrome's DevTools user-agent override on the initial new tab, including user-agent client hints. The actual device, hardware and OS do not change. New tabs use their normal browser identity. Chrome may display its debugging notification. Do not use this mode to evade access controls or device requirements. To turn it off, close the test window or use Stop compatibility in current tab.

The optional debugger permission is powerful: it lets the extension apply the user-agent override. The source does not collect page contents, credentials or browsing history. The extension does not remove iframe security headers or proxy websites.

The side panel provides a link to the official ChatGPT website. Direct ChatGPT conversations inside the Cloudbook web sidebar require a separate AI backend.

Chrome extensions must be installed locally; GitHub Pages cannot install them automatically. Managed browsers may prohibit unpacked extension installation. This extension is not published in the Chrome Web Store. JavaScript was syntax checked but the extension has not been run in an installed Chrome environment.
