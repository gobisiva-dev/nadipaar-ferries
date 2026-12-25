# Fix log

| Ticket | Status | Root cause (why it happened) | Fix (file and what you changed) | How you checked | Commit |
| --- | --- | --- | --- | --- | --- |
| WEB-106 | Fixed | The general badge rule in the CSS came after the status colours, so every badge showed green | css/style.css: moved/fixed the status badge rules so Running is green, Delayed is amber and Cancelled is red | Opened index.html on phone and checked all three badges | https://github.com/gobisiva-dev/nadipaar-ferries/commit/6bfcfeb |
| WEB-107 | Fixed | The jetty photo had a fixed height, so it was squashed when the screen width changed | css/style.css / jetties.html: made the photo height auto so it keeps its shape | Opened jetties.html on phone and laptop, photo looks normal | https://github.com/gobisiva-dev/nadipaar-ferries/commit/10cfbfb |
| WEB-108 | Fixed | The Lohapul link and the section id did not match | jetties.html: corrected the Lohapul link/id so they match | Tapped Lohapul on the Jetties page, it jumps to the section | https://github.com/gobisiva-dev/nadipaar-ferries/commit/7e4c16c |
| WEB-110 | Fixed | The time was joined without padding single digits, so 07:00 showed as 7:0 | js/next-ferry.js: padded hours and minutes to two digits | Checked the Next boats box, times show as 07:00 | https://github.com/gobisiva-dev/nadipaar-ferries/commit/6b0e3e6 |
| WEB-112 | Fixed | fares.html had no title and no description | fares.html: added a clear page title and a one-line meta description | Opened fares.html, browser tab shows the title | https://github.com/gobisiva-dev/nadipaar-ferries/commit/0a40808 |

## Notes

- One thing you learned about the browser's developer tools: I can inspect an element to see which CSS rule is applied.