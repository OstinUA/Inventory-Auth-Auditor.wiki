## Troubleshooting Common Issues

### Domains Not Processing or Showing Network Errors

**Problem:** The extension is unable to fetch `ads.txt` or `app-ads.txt` files from target domains, resulting in "Failed to fetch" or general network errors in the results table.

**Solution:**
1.  **Verify Domain Accessibility:** Manually try to access `https://example.com/ads.txt` or `https://example.com/app-ads.txt` in your browser. If it's inaccessible, the issue is with the domain's server, not the extension.
2.  **Check Protocol (HTTP/HTTPS):** Ensure your target domain list uses the correct protocol (e.g., `https://` for secure sites). The extension attempts both but relies on the domain being reachable.
3.  **Firewall/Proxy Interference:** Corporate firewalls or proxies can block the extension's network requests. Try running the extension on a different network if possible.
4.  **`host_permissions`:** The extension requires broad `host_permissions` (configured in `manifest.json`) to fetch content from any domain. Ensure your Chrome profile isn't restricting these.

### Validation Results Are "Invalid" Despite Lines Appearing Correct

**Problem:** Lines you expect to be valid are marked as "Invalid" by the extension.

**Solution:**
1.  **Line-Level Semantic Validation:** This extension performs **line-level semantic validation**, not just format checks. It strictly verifies:
    *   **Partner Domain:** The domain must exactly match one in your reference set.
    *   **Publisher ID:** The publisher ID must be identical to one in your reference set.
    *   **Relationship Type:** (`DIRECT` or `RESELLER`) must precisely match the reference.
    *   **Certification Authority ID (Optional):** If present in your reference, it must match.
2.  **Exact Matching:** Spaces, capitalization, or extra parameters not present in your reference line will cause a mismatch. For instance, `google.com, pub-123, DIRECT` is different from `google.com,pub-123,DIRECT`.
3.  **Reference List Accuracy:** Double-check your input in the "Reference lines" text area. Any typo or formatting difference in your reference data will lead to validation failures.
4.  **Parser Edge Cases:** While resilient, ensure the `ads.txt` / `app-ads.txt` file itself is not malformed in a way that prevents standard parsing.

### Extension Appears Frozen or Very Slow for Many Domains

**Problem:** The extension's UI (status text, progress bar) doesn't update, or processing takes an unusually long time.

**Solution:**
1.  **Reduce Batch Size:** In the extension's popup, lower the "Batch Size" setting. Processing too many domains concurrently can strain network resources and lead to timeouts or slow responses.
2.  **Monitor Status Text & Progress Bar:** Observe the `statusText` and `progressBar` elements in the popup. They provide real-time feedback on domain fetching and processing.
3.  **Check Console for Errors:** Open Chrome's Developer Tools (F12), navigate to the "Console" tab, and select the context for the extension's popup. Look for JavaScript errors that might indicate an unexpected issue halting execution.
4.  **Network Latency:** Slow responses from the target servers will naturally increase processing time. This is outside the extension's direct control.