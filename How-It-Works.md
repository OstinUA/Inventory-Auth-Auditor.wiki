This page describes the runtime flow of the Ads.txt/App-ads.txt Line Valid-checker Chrome extension.

## Extension Activation & Initialization

### Trigger
When a user clicks the extension's icon in the Chrome browser, the `background.js` service worker activates. `background.js` then executes a `chrome.windows.create` API call to open `popup.html` in a new, dedicated popup window, configured to a width of 1050 pixels and a height of 900 pixels.

### UI Loading and State Restoration
The `popup.html` page loads, triggering the execution of `popup.js`. `popup.js`'s `DOMContentLoaded` listener initializes all user interface elements, including input fields for target domains and reference lines, selection menus for file type, view mode, batch size, and the results table. Immediately, it makes an API call to `chrome.storage.local.get` to retrieve and restore any previously saved user settings for these inputs.

## Validation Workflow

### User Input and Start
The user provides target domains in the `targetList` textarea and reference lines in the `refList` textarea. They also select the desired `fileType` (`ads.txt` or `app-ads.txt`), `viewMode` for results, and `batchSize` for processing. Clicking the "Run" button (`runBtn`) in `popup.js` initiates the validation process. Before starting, the current settings are saved using `chrome.storage.local.set`.

### Domain Processing and Network Requests
The extension iterates through the user-provided target domains, potentially processing them in batches. For each domain, it dynamically constructs the full URL for the `ads.txt` or `app-ads.txt` file (e.g., `https://example.com/ads.txt`). It then performs an HTTP GET request using the browser's `fetch` API to retrieve the content of this file. The `manifest.json`'s `host_permissions` (`"http://*/*", "https://*/*"`) explicitly allow these cross-origin network requests.

### Line-Level Validation Logic
Upon successfully fetching a file, the extension parses its content line by line. Each line from the fetched file is semantically validated against the user-provided "reference lines" in `refList`. This core logic verifies the partner domain, publisher ID, and relationship type (e.g., `DIRECT` or `RESELLER`) of each line against the reference set to determine its validity.

## Outputs and Control

### Real-time Feedback
As the validation progresses, `popup.js` updates various UI elements, including `statusText`, `statsBar`, `progressBar`, and `progressContainer`, to provide real-time status and statistics. The validation outcomes for each processed line (valid, invalid, etc.) are stored in `globalResults` and dynamically rendered into the `resultsTable` via `tableBody`.

### Data Export
Users can export the `globalResults` data by clicking the "Download" button (`downloadBtn`). The specific export format (e.g., CSV or JSON) is handled internally. Additionally, the "Copy" button (`copyBtn`) allows users to copy the results directly to their clipboard.

### Abort Option
The "Stop" button (`stopBtn`) provides an immediate mechanism to halt the ongoing validation process. Clicking it sets an `aborted` flag within `popup.js`, which signals the processing loop to terminate.