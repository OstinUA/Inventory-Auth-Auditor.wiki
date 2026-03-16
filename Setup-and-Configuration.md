## Prerequisites

To use the Ads.txt/App-ads.txt Line Valid-checker, you will need:

*   **Google Chrome Browser**: The extension is built for Chrome (or Chromium-based browsers).
*   **Local Copy of the Repository**: Download or clone the repository to your local machine.

## Installation

The extension is installed by loading it as an unpacked extension in your Chrome browser.

1.  **Download/Clone**: Obtain the repository files by cloning `git clone https://github.com/OstinUA/Ads.txt-App-ads.txt-line-Valid-checker.git` or downloading the ZIP file and extracting it.
2.  **Open Chrome Extensions Page**: Navigate to `chrome://extensions` in your Chrome browser.
3.  **Enable Developer Mode**: Toggle on the "Developer mode" switch, usually located in the top-right corner of the extensions page.
4.  **Load Unpacked**: Click the "Load unpacked" button.
5.  **Select Repository Folder**: Browse to the directory where you downloaded/cloned the `Ads.txt-App-ads.txt-line-Valid-checker` repository and select that folder.
6.  **Verify Installation**: The "Ads.txt/App-ads.txt line Valid-checker" extension should now appear in your list of installed extensions. An icon will appear in your browser's toolbar.

## Environment Variables and Secrets

This Chrome extension operates entirely client-side within the browser environment. It does **not** utilize traditional server-side environment variables or external API secrets.

All configuration is managed directly within the extension's popup interface and saved using Chrome's local storage (`chrome.storage.local`) for persistence between sessions. These are user-specific settings, not system-wide environment variables.

### User-Configurable Settings (Stored Locally)

*   **`targets`**: A list of domains (one per line) to be checked for `ads.txt` or `app-ads.txt` files.
*   **`refs`**: Reference `ads.txt` or `app-ads.txt` lines (one per line) against which target domains are validated.
*   **`fileType`**: Selects whether to validate `ads.txt` or `app-ads.txt` files.
*   **`viewMode`**: Determines how results are displayed (e.g., all results, only mismatches).
*   **`batchSize`**: Configures the number of domains to process concurrently, affecting performance and resource usage.

---
*Generated from [3091c93](https://github.com/OstinUA/Ads.txt-App-ads.txt-line-Valid-checker/commit/3091c93a7b5f81ee41b3a5358c0cb64e27320f51) · 2026-03-16 09:41 UTC*