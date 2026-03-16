### Extension Activation

*   **Trigger**: A user clicks the "Ads.txt/App-ads.txt line Valid-checker" icon in the Chrome browser toolbar.
*   **Logic**: The `background.js` service worker, listening for `chrome.action.onClicked` events, is activated.
*   **Output**: A new Chrome popup window (`popup.html`) is created and displayed, with predefined dimensions (1050x900 pixels).

### User Interface Initialization & State Management

*   **Trigger**: The `popup.html` page loads within the created window.
*   **Logic**: `popup.js` executes its `DOMContentLoaded` listener. It calls `loadState()` to retrieve previously saved user inputs (target domains, reference lines, selected file type, view mode, batch size) from `chrome.storage.local`.
*   **Output**: The popup's UI elements (`targetList`, `refList`, `fileTypeSel`, `viewModeSel`, `batchSizeSel`) are populated with the last-used settings.

### Validation Process Initiation

*   **Trigger**: The user enters target domains and reference `ads.txt`/`app-ads.txt` lines, configures options, and clicks the "Run" button (`runBtn`).
*   **Logic**:
    *   `popup.js` first calls `saveState()` to persist the current configuration to `chrome.storage.local`.
    *   It parses the user-provided target domains and reference lines from the input fields.
    *   The `progressBar`, `statusText`, and `resultsTable` elements are reset or initialized to reflect a new validation run.

### Core Validation Logic

*   **Logic**:
    *   The script iterates through each target domain provided, potentially processing them in batches as configured by `batchSizeSel`.
    *   For each domain, it constructs the correct URL for either `ads.txt` or `app-ads.txt` based on the `fileTypeSel` selection.
    *   **API Calls**: It makes HTTP `fetch` requests to retrieve the content of the `ads.txt`/`app-ads.txt` file from each target domain. The extension includes resilient network handling and retry logic for network failures.
    *   **Line-level Semantic Validation**:
        *   The fetched file content is parsed line by line.
        *   Each line is extracted for key components: partner domain, publisher ID, and relationship type (`DIRECT` or `RESELLER`).
        *   These extracted components are then compared against the user-defined "reference set" (`refList`) to determine the line's validity.
    *   **Intermediate Outputs**: The `statusText` and `progressBar` are updated in real-time to show progress. Validated lines, along with their status and details, are appended to the `resultsTable` in `popup.html`.
    *   **User Action**: Clicking the `stopBtn` sets an `aborted` flag, signaling the processing loop to halt.

### Final Output & Export

*   **Trigger**: The validation process completes for all domains or is manually aborted.
*   **Logic**: The `globalResults` array holds all processed validation entries.
*   **Output**:
    *   The `statusText` element updates to indicate completion or abortion of the validation run.
    *   The `resultsTable` in `popup.html` displays the final, comprehensive list of validation results.
    *   **Export**: Clicking the `downloadBtn` triggers the generation of an audit-ready export file (e.g., CSV), formatted from `globalResults`, which is then downloaded by the browser.
    *   **Copy**: Clicking the `copyBtn` copies the formatted validation results from `globalResults` to the user's clipboard.

---
*Generated from [a22dd32](https://github.com/OstinUA/Ads.txt-App-ads.txt-line-Valid-checker/commit/a22dd32691f007492c1baa6560b01f823cfa593b) · 2026-03-16 09:24 UTC*