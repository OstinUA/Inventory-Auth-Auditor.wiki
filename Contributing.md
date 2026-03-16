## Running Locally

To get the Ads.txt/App-ads.txt Line Valid-checker running for development:

1.  **Clone the repository**: `git clone https://github.com/OstinUA/Ads.txt-App-ads.txt-line-Valid-checker.git`
2.  **Open Extension Management**: Navigate to `chrome://extensions` in your Chrome or Brave browser.
3.  **Enable Developer mode**: Toggle the "Developer mode" switch, usually in the top-right corner.
4.  **Load Unpacked**: Click the "Load unpacked" button.
5.  **Select Directory**: Choose the cloned `Ads.txt-App-ads.txt-line-Valid-checker` directory.
6.  The extension icon will appear in your browser toolbar. Click it to open `popup.html` and begin testing.

## Code Style

This project adheres to a lightweight, dependency-free, browser-native JavaScript architecture. When contributing:

*   **Follow existing patterns**: Maintain consistency with the current JavaScript (e.g., `popup.js`, `background.js`), HTML, and CSS styles.
*   **Plain JavaScript**: Avoid external frameworks or complex build steps unless explicitly agreed upon.
*   **Readability**: Prioritize clear, concise, and well-commented code.
*   **Formatting**: Use consistent indentation and spacing. While no specific linter is enforced, aim for uniform code style.

## Pull Request Process

We welcome contributions that address bugs, enhance features, or improve existing functionality.

1.  **Fork & Branch**: Fork the repository and create a new branch from `main` for your changes (`git checkout -b feature/your-feature-name`).
2.  **Commit Changes**: Make your changes with clear, descriptive commit messages.
3.  **Test Locally**: Ensure your changes work as expected and do not introduce regressions (see "Testing" below).
4.  **Open PR**: Submit a pull request to the `main` branch of the `OstinUA/Ads.txt-App-ads.txt-line-Valid-checker` repository.
5.  **Description**: Provide a detailed description of your changes, reference any related issues, and explain the problem your PR solves.

## Testing

Given this Chrome extension's focus on line-level validation:

*   **Manual Verification**: The primary method for testing involves loading the extension locally and manually verifying functionality through its popup UI.
*   **Reproduce Bugs**: If fixing a bug, first ensure you can reliably reproduce it using the steps provided in the bug report.
*   **Input Data**: Test with various combinations of target domains and reference lines, including valid, invalid, and edge cases, for both `ads.txt` and `app-ads.txt` modes.
*   **No Automated Tests (Currently)**: There are currently no automated unit or integration tests defined within the repository. Focus on thorough manual testing.