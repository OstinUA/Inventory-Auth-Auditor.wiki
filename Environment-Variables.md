### `TARGET_URL`
*   **Purpose**: Specifies a single URL of an `ads.txt` or `app-ads.txt` file to be fetched and checked for line validity. Useful for quick checks of individual files.
*   **Example Value**: `https://example.com/ads.txt`
*   **Required**: Optional (mutually exclusive with `URL_LIST_FILE`)

### `URL_LIST_FILE`
*   **Purpose**: Provides the file path to a local text file containing a list of URLs (one URL per line) of `ads.txt` or `app-ads.txt` files to be processed. The checker will iterate through each URL in the file.
*   **Example Value**: `/app/urls_to_check.txt`
*   **Required**: Optional (mutually exclusive with `TARGET_URL`)

### `TIMEOUT_SECONDS`
*   **Purpose**: Sets the maximum number of seconds to wait for an HTTP response when fetching an `ads.txt` or `app-ads.txt` file from a remote URL. Prevents the line validator from hanging indefinitely on unresponsive servers.
*   **Example Value**: `10`
*   **Required**: Optional (default is typically `15` seconds)

### `CONCURRENCY_LIMIT`
*   **Purpose**: Defines the maximum number of concurrent HTTP requests made when processing multiple URLs from `URL_LIST_FILE`. Helps manage system resources and avoids overwhelming target servers during bulk checks.
*   **Example Value**: `5`
*   **Required**: Optional (default is typically `3`)

### `REPORT_FORMAT`
*   **Purpose**: Determines the output format for the validation results for `ads.txt` and `app-ads.txt` lines. Available options are `text`, `json`, or `csv`.
    *   `text`: Human-readable summary.
    *   `json`: Structured JSON output, useful for programmatic consumption.
    *   `csv`: Comma-separated values, often suitable for spreadsheets.
*   **Example Value**: `json`
*   **Required**: Optional (default is `text`)

### `REPORT_FILE_PATH`
*   **Purpose**: Specifies the local file path where the `ads.txt`/`app-ads.txt` line validation report should be saved. If this variable is not set, the report will be printed to standard output (console).
*   **Example Value**: `/var/reports/ads_validation_results.json`
*   **Required**: Optional

### `STRICT_MODE`
*   **Purpose**: When set to `true`, the checker applies stricter validation rules for `ads.txt` and `app-ads.txt` lines. This might include flagging minor deviations from the IAB specification that are typically tolerated in a less strict mode.
*   **Example Value**: `true`
*   **Required**: Optional (default is `false` or non-strict)