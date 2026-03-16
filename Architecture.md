## Overall Architecture
The extension operates as a client-side Chrome Manifest V3 application. Its architecture prioritizes resilience, user privacy, and direct interaction within the browser environment. All core validation, parsing, and rendering logic executes locally within the extension's popup window, without reliance on external backend services.

## Key Components & Interactions
### `manifest.json`
This file defines the extension's metadata, permissions (`storage` for local data, `host_permissions` for network requests to any domain), and entry points. It declares `background.js` as the Service Worker and implicitly `popup.html` as the UI for the browser action button.

### `background.js` (Service Worker)
Functions as a lightweight event listener. Its sole responsibility is to open `popup.html` in a new popup window when the user clicks the extension icon in the browser toolbar. It does not contain any validation logic.

### `popup.html` & `popup.js` (User Interface & Core Logic)
*   **`popup.html`**: Provides the user interface. This includes input fields for target domains and reference lines, configuration options (file type, batch size, view mode), action buttons (Run, Stop, Download, Copy), and display elements (results table, progress bar, status text).
*   **`popup.js`**: Contains the bulk of the application's logic.
    *   **UI Management**: Handles DOM manipulation, event listeners for user interactions, and dynamic rendering of validation results.
    *   **State Management**: Loads and saves user inputs and settings (target domains, reference lines, configuration) to `chrome.storage.local` for persistence across browser sessions.
    *   **Validation Pipeline**: Orchestrates fetching, parsing, normalizing, and comparing `ads.txt`/`app-ads.txt` lines. This pipeline incorporates resilient network handling (e.g., retries, secure/fallback protocols) and intelligent content analysis (e.g., soft-404 detection). It performs line-level semantic validation against user-provided reference data.
    *   **Reporting**: Generates CSV exports and clipboard-ready text summaries from processed results.

## Data Flow & Persistence
User-provided input (target domains, reference lines) and configuration settings are captured by `popup.js` and stored persistently using `chrome.storage.local`. When the validation process is initiated, `popup.js` fetches ads.txt/app-ads.txt data directly from remote URLs using the `host_permissions` granted in `manifest.json`. This data is processed in-memory, and the `popup.html` interface is updated incrementally. All processed results are temporarily held in the `globalResults` array within `popup.js` for display and export operations.

## Design Principles
*   **Client-Side Execution**: All core logic runs within the browser, ensuring user privacy and local performance.
*   **Resilience**: Robust network handling, retries, and soft-404 detection are built into the fetch pipeline.
*   **Modularity**: Clear separation of concerns between the background service worker, UI presentation, and core validation logic.
*   **Vanilla Stack**: Minimal dependencies (Vanilla JavaScript, HTML, CSS) for a lightweight footprint and ease of maintenance.