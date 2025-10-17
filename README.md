# GitHub User Profile Lookup

This is a single-page web application (SPA) built purely with vanilla HTML, CSS, and JavaScript. It allows users to look up GitHub profiles by username, displaying key information such as the user's name, bio, followers, public repositories, and account creation date.

The application is designed to be fully client-side, responsive, and accessible, providing real-time feedback on the lookup status using an ARIA live region.

## Features

*   **GitHub User Lookup:** Enter a GitHub username to fetch and display their public profile information.
*   **Real-time Status Alerts:** An `aria-live` region (`#github-status`) provides immediate feedback on the lookup process (started, succeeded, or failed) for screen reader users. Visual alerts are also displayed.
*   **Error Handling:** Gracefully handles cases like invalid usernames, users not found, and network issues.
*   **Loading States:** Disables the lookup button and provides a loading message during API calls.
*   **Responsive Design:** Adapts to various screen sizes for a consistent user experience on desktops, tablets, and mobile devices.
*   **Vanilla Stack:** Built without any frameworks or build tools, using only native browser capabilities.

## Technologies Used

*   **HTML5:** For structuring the web content.
*   **CSS3:** For styling and responsive design.
*   **JavaScript (ES6+):** For all interactive functionalities, including fetching data from the GitHub API.

## Setup and Usage

This is a single-page application, so setup is incredibly simple:

1.  **Save the file:** Save the `index.html` file to your local computer.
2.  **Open in browser:** Double-click the `index.html` file, or drag it into your web browser.

That's it! The application will load directly in your browser.

### How to Use:

1.  Enter a GitHub username (e.g., `octocat`, `google`, `microsoft`) into the input field.
2.  Click the "Lookup User" button.
3.  The application will fetch the user's profile data from the GitHub API and display it below the form.
4.  Status messages will appear below the input field, indicating the progress or outcome of the lookup.

## Accessibility Notes

*   The `#github-status` element is an `aria-live="polite"` region. This means screen readers will announce updates to its content without interrupting the user's current task, making the application's feedback accessible.
*   Form elements have associated labels for improved usability and accessibility.
*   Loading states are communicated visually and via the `aria-live` region.

## Code Structure

The entire application is contained within a single `index.html` file:

*   **`<head>`:** Contains metadata, page title, and embedded CSS for styling.
*   **`<body>`:**
    *   A main container `div` holds the application's content.
    *   A `<h1>` tag for the page title.
    *   A `<form>` for user input and the lookup button.
    *   A `div` with `id="github-status"` and `aria-live="polite"` to provide status updates. This element is initially `sr-only` (screen reader only) but becomes visually apparent when a status message needs to be displayed.
    *   A `div` with `id="github-user-data"` to display the fetched profile information. This element is initially hidden.
    *   An embedded `<script>` tag at the end of the `<body>` contains all the JavaScript logic.

## JavaScript Details

The JavaScript code handles the following:

*   **DOM Element Selection:** Retrieves references to all necessary HTML elements.
*   **`setStatusMessage(message, type, announceVisually)`:** A utility function to update the `#github-status` element. It can display messages visually with different styling (info, success, error) or make them `sr-only` if visual display is not required but an ARIA announcement is.
*   **`formatCreationDate(dateString)`:** A helper function to parse and format the `created_at` date from the GitHub API into a more readable string.
*   **`handleGitHubLookup(event)`:** The core asynchronous function triggered by form submission.
    *   It prevents the default form submission.
    *   Validates the input username.
    *   Sets loading states and initial status messages.
    *   Uses `fetch()` to make a GET request to `https://api.github.com/users/{username}`.
    *   Parses the JSON response.
    *   Checks `response.ok` to differentiate between successful API responses and HTTP errors (e.g., 404 Not Found).
    *   Populates the `#github-user-data` elements with the fetched data on success.
    *   Hides/shows the `#github-user-data` section as appropriate.
    *   Updates the `#github-status` with success or error messages.
    *   Includes `try...catch` for network-related errors.
    *   Ensures the button is re-enabled in a `finally` block.
*   **`DOMContentLoaded` Listener:** Ensures the JavaScript runs only after the entire HTML document has been loaded and parsed.

## License

This project is open-sourced under the MIT License. See the `LICENSE` file for more details.