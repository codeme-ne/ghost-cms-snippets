# Ghost CMS Code Snippets

Boost your Ghost blog with three lightweight snippets, designed to be copied directly into Ghost's Code Injection feature.

Instantly add useful functionality like image lazy loading, a "scroll to top" button, and the automatic opening of external links in a new tab. Each snippet is standalone, performance-optimized, and requires no theme editing, ensuring your site stays fast and easy to maintain.

## Features

-   **Automatic Lazy Loading for Images**: Improves page load times by deferring the loading of off-screen images.
-   **Customizable "Scroll to Top" Button**: A simple, customizable button that allows users to quickly navigate back to the top of the page.
-   **Open External Links in a New Tab**: Automatically sets all external links to open in a new browser tab for better user experience and security.

## Installation

To use these snippets, open the corresponding file in the `snippets/` directory, copy the code, and paste it into the Ghost Admin Code Injection tool.

1.  Log in to your Ghost Admin panel.
2.  Go to **Settings** -> **Code Injection**.
3.  Paste the snippets into the **Site Header** or **Site Footer** section. For styles and HTML it's often best to use the header, for scripts the footer.

## Usage

Each snippet is located in its own file within the `snippets/` directory for easy access.

### Automatic Lazy Loading for Images
**File:** `snippets/automatic-lazy-loading.html`

This snippet automatically adds the `loading="lazy"` attribute to all `<img>` tags on your site. Modern browsers will then only load images when they are about to enter the viewport.

### "Scroll to Top" Button
**File:** `snippets/scroll-to-top-button.html`

This adds a button that appears when the user scrolls down the page.

-   **Customization**: You can easily change the colors of the button by modifying the CSS variables at the top of the `<style>` block.

    ```css
    #scrollToTopBtn {
      /* CUSTOMIZE COLORS HERE */
      --button-bg: #555; /* Background color */
      --button-hover-bg: #333; /* Background color on hover */
      --button-color: white; /* Color of the arrow */
    }
    ```

### Open External Links in a New Tab
**File:** `snippets/open-external-links-new-tab.html`

This script automatically finds all links on your page that point to a different domain and makes them open in a new tab. It also adds `rel="noopener noreferrer"` for security reasons.

## Contributing

Contributions are welcome! If you have a snippet you'd like to add or an improvement to an existing one, feel free to open a pull request.

## License

This project is released into the public domain via [The Unlicense](LICENSE).
