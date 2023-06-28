Progressive Enhancement is an approach to building websites that ensures all users can access the basic content and functionality, regardless of their device or browser. It starts with creating a simple version of the website that works on any device. Then, enhancements and additional features are added for users with more advanced technology.

Here are some key points about progressive enhancement:

- Semantic HTML: Use clear and meaningful HTML markup to structure the content, making it accessible and search engine-friendly.
- Separation of Concerns: Separate content (HTML), presentation (CSS), and behavior (JavaScript) to make development and maintenance easier.
- Responsive Web Design: Create flexible layouts and adapt the design based on the device screen size using CSS media queries.
- Feature Detection: Check for browser features using JavaScript libraries like Modernizr to adapt the website's behavior for different browsers.
- Graceful Degradation: Ensure the website still functions and provides a good user experience even if some features are not supported by older browsers.
- Performance Optimization: Optimize file sizes, reduce HTTP requests, optimize images, and implement caching strategies to improve website performance.
- Accessibility:Build websites that are accessible to all users, including those with disabilities, by using proper HTML structure and following accessibility standards.
- Enhancement Layers: Add enhanced features and experiences for users with modern technology while ensuring the basic usability of the website for all users.

- Progressive enhancement focuses on inclusivity, accessibility, and scalability, providing a better user experience across different devices and browsers.


Some of the progressive enhancement topics I implemented in my app are:
- acessibility: All the images have alt text so screenreader can read it. I also added an invisible H1's so the screenreader can read the topics. So the app is more accessible for the screenreader.
- Graceful Degradation: Added a fallback font for the older browsers. Error messages if the javascript is disabled and made the website still available if the CSS doesn't work.
-Semantic HTML: checked the html in the W3C validatior.

