## Prerequisites

The Ads.txt / App-ads.txt Line Valid-checker operates exclusively as a Google Chrome Extension. To use it, you will need:

*   **Google Chrome Browser**: Ensure you are running a recent stable version of Google Chrome.

## Installation Steps

To install the extension for local development or by side-loading:

1.  **Clone the Repository**: Download or clone the `OstinUA/Ads.txt-App-ads.txt-line-Valid-checker` repository to your local machine.
    ```bash
    git clone https://github.com/OstinUA/Ads.txt-App-ads.txt-line-Valid-checker.git
    ```
2.  **Open Chrome Extensions**: In your Chrome browser, navigate to `chrome://extensions`.
3.  **Enable Developer Mode**: Locate the "Developer mode" toggle switch, usually found in the top-right corner of the extensions page, and turn it on.
4.  **Load Unpacked**: Click the "Load unpacked" button that appears in the top-left area.
5.  **Select Directory**: Browse to the directory where you cloned the repository (e.g., `Ads.txt-App-ads.txt-line-Valid-checker`) and select it.

The extension will now appear in your list of installed extensions, and its icon will be visible in your Chrome toolbar.

## Configuration

This extension does not utilize traditional environment variables or secrets. All operational settings are managed directly through the extension's user interface within its popup window and are stored in Chrome's local storage for persistence.

The configurable settings, which can be found in the extension's popup UI (managed by `popup.js` and `chrome.storage.local` API), include:

*   **Target Domains (`targetList`)**: A textarea where you input the list of domains for `ads.txt` or `app-ads.txt` validation.
*   **Reference Lines (`refList`)**: A textarea for entering your approved `ads.txt`/`app-ads.txt` lines to validate against.
*   **File Type (`fileType`)**: A dropdown to select whether to validate `ads.txt` or `app-ads.txt` files.
*   **View Mode (`viewMode`)**: A dropdown to control how the validation results are displayed.
*   **Batch Size (`batchSize`)**: A dropdown to set the number of concurrent network requests the extension will make during validation.

These settings are persisted locally per user and do not require any external configuration files or system-level environment variables.