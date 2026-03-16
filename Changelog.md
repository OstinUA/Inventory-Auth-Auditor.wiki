## Version 1.2.0
### Initial Release & Core Features
Introduced the foundational version of the `Ads.txt / App-ads.txt Line Valid-checker` Chrome Extension. This release focuses on robust line-level semantic validation for `ads.txt` and `app-ads.txt` files, specifically verifying partner domains, publisher IDs, and relationship types (`DIRECT`/`RESELLER`) against user-defined reference sets. Key capabilities include:

*   **Line-Level Validation:** Granular checking beyond just file existence, ensuring compliance with IAB specifications for `ads.txt` and `app-ads.txt` entries.
*   **Bulk Domain Processing:** Efficiently validate lines across multiple domains concurrently, streamlining the validation workflow for large portfolios.
*   **Audit-Ready Exports:** Generate comprehensive validation reports suitable for compliance audits and internal record-keeping.
*   **Resilient Network Handling:** Designed with robust network handling to manage potential instabilities and ensure consistent performance during validation.

### Technical Foundations
Developed as a **Manifest V3** Chrome Extension, adhering to the latest browser extension standards for enhanced security, performance, and future compatibility. The project maintains a lightweight, dependency-free architecture to ensure optimal browser resource usage and maintainability.

## Active Development & Future Enhancements
This project is under active development, with ongoing efforts to refine its capabilities and address evolving AdOps needs. Future updates may include:

*   Improvements to parser logic to handle emerging `ads.txt` / `app-ads.txt` edge cases and non-standard implementations more gracefully.
*   Enhancements to the user interface and overall ergonomics for a smoother validation workflow, making the tool even more intuitive for AdOps teams.
*   Further tightening of export functionalities for even greater audit confidence and custom reporting options.
*   Expansion of validation rules to cover additional compliance requirements or industry best practices.