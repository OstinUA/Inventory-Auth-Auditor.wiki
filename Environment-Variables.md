### Environment Variables

This application uses environment variables for configuration. You can set them directly in your environment or by creating a `.env` file in the project's root directory, which will be loaded automatically.

### `DEBUG`
*   **Purpose:** Controls whether the application runs in debug mode. When set to `true`, it enables detailed error messages and might activate development-specific features, such as auto-reloading the server on code changes during local development.
*   **Example Value:** `true` or `false`
*   **Required/Optional:** Optional. Defaults to `false`.

### `ALLOWED_HOSTS`
*   **Purpose:** A comma-separated list of hostnames (e.g., domain names, IP addresses) that the application is permitted to serve. This is a crucial security setting to prevent HTTP Host header attacks. Using `*` will allow all hosts, which is generally not recommended for production environments.
*   **Example Value:** `localhost,127.0.0.1,ads-checker.example.com`
*   **Required/Optional:** Optional. Defaults to `*` (allowing all hosts).

### `SENTRY_DSN`
*   **Purpose:** The Data Source Name (DSN) for integrating with Sentry error tracking. Providing a valid Sentry DSN enables the application to capture and report errors and exceptions to your Sentry project, assisting in monitoring the application's health and performance.
*   **Example Value:** `https://your_public_key@o0.ingest.sentry.io/your_project_id`
*   **Required/Optional:** Optional. If this variable is not provided, Sentry error reporting will be disabled.

---
*Generated from [7f8526b](https://github.com/OstinUA/Ads.txt-App-ads.txt-line-Valid-checker/commit/7f8526b359ab1cb71b7404d986524c5478b878bc) · 2026-03-16 09:30 UTC*