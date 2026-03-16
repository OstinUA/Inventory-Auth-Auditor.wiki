## Setup Prerequisites

### Required Tools
*   **Google Chrome** (or any Chromium-based browser compatible with Manifest V3 extensions).
*   **Git** for cloning the repository.

## Local Installation

### Step-by-step Setup
To set up and run the Ads.txt/App-ads.txt line Valid-checker extension locally:

1.  **Clone the repository**: Open your terminal or command prompt and execute:
    ```bash
    git clone https://github.com/your-username/Ads.txt-App-ads.txt-line-Valid-checker.git
    ```
    (Replace `your-username` if you have forked the repository).
2.  **Navigate to the project directory**:
    ```bash
    cd Ads.txt-App-ads.txt-line-Valid-checker
    ```
3.  **Open Chrome Extensions management page**: In your Chrome browser, go to `chrome://extensions/`.
4.  **Enable Developer mode**: Locate the "Developer mode" toggle (usually in the top-right corner of the page) and switch it on.
5.  **Load unpacked extension**: Click the "Load unpacked" button that appears.
6.  **Select the repository folder**: Browse to and select the root directory of the `Ads.txt-App-ads.txt-line-Valid-checker` repository you cloned in step 1.

The extension icon will now appear in your browser's toolbar. Click it to open the validation popup.

## Configuration

### Extension Settings
This project is a client-side Chrome Extension and does not utilize traditional environment variables (like `.env` files) or external secrets for its operation. All user-configurable settings are managed directly through the extension's popup user interface and are persisted locally within your browser using `chrome.storage.local`.

Key settings configurable via the extension's UI include:
*   **Target List**: The list of domains for which `ads.txt` or `app-ads.txt` files will be fetched and validated.
*   **Reference List**: The canonical set of `(domain, publisher-id, account-type)` tuples used for validation against target files.
*   **File Type**: Selects between `ads.txt` and `app-ads.txt` validation modes.
*   **View Mode**: Filters the displayed results (e.g., to show only warnings or errors).
*   **Batch Size**: Controls the number of concurrent network requests for domains (`2`, `5`, `10`, `20`) to balance speed and stability.