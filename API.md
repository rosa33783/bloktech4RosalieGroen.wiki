API (Application Programming Interface) is like a bridge that allows different software applications to talk to each other and share information. It's a set of rules that helps developers access certain features or data from other systems or services.

Web APIs are a type of API that web servers use to provide access to their resources over the internet. They use a standardized protocol called HTTP to let applications retrieve data or perform actions on the server.

External APIs, on the other hand, are APIs created by other organizations or companies. They offer specific functionalities or services that developers can use in their own applications. For example, social media platforms, weather services, or payment gateways provide external APIs that developers can integrate into their apps to add social sharing, weather information, or online payment capabilities.

APIs make it easier for developers to connect their applications with other systems or services without having to build everything from scratch. They provide a way to access data, perform actions, and use features from external sources, expanding the capabilities of their own applications.

The API's I used for this app are fetch and an weatherAPI. I didn't want to make it too hard for myself so I went with some easy ones. Here I have a little research about the fetch and weather API:

# Fetch
The Fetch API is a modern JavaScript interface that provides a way to make network requests to retrieve resources from a server. It is built into web browsers and allows developers to interact with web APIs and fetch data asynchronously.

With the Fetch API, developers can send HTTP requests, such as GET, POST, PUT, DELETE, etc., to retrieve data from an API endpoint. The Fetch API returns a Promise that resolves to the response from the server.

Here's a breakdown of how the Fetch API works and then how I implemented it in my project:

Constructing a Request: Developers create a Request object by specifying the URL of the resource they want to fetch, along with any additional parameters such as headers, request method, body, etc.
Sending the Request: Once the Request object is constructed, it is passed to the fetch() function, which initiates the network request and returns a Promise.
Handling the Response: The Promise returned by fetch() resolves to the Response object, representing the response received from the server. Developers can then extract the desired data from the response, handle errors, and perform further processing.
Parsing the Response: The Response object provides methods to read the response body, which can be in various formats such as JSON, text, or binary data. Developers can use these methods, such as response.json(), response.text(), or response.blob(), to extract the data accordingly.
The Fetch API offers a simple and flexible way to interact with APIs and retrieve data from servers. It supports modern features like Promises, allowing for asynchronous and non-blocking network requests. Additionally, it provides options for customizing request headers, handling authentication, and controlling caching behavior.

The Fetch API has become the recommended approach for making HTTP requests in modern JavaScript applications, replacing older techniques like XMLHttpRequest. It simplifies the process of fetching data from servers and is widely supported by modern browsers and JavaScript frameworks.

I used the fetch API to get the data from the weather API so it's like two in one. 

# Weather API

The OpenWeatherMap API is a weather data provider that offers real-time weather information and forecasts for various locations worldwide. Developers can use this API to access current weather data by providing latitude and longitude coordinates. The API returns weather data in JSON format, which can be parsed to extract details such as temperature, humidity, wind speed, and weather descriptions. To use the API, developers need to sign up and obtain an API key. The OpenWeatherMap API provides additional features for weather forecasts, historical data, UV index, air pollution data, and more. I used the weather API in my project so the users could check out the weather at their location so they could possibly take their hobby outside.