## Client side versus server side rendering

One of the main goals of this project to convert a client side rendered app to a server side rendered app. There are some main pros and cons to both.

### Client side rendering

- Client side rendering is faster because the server doesn't have to render the page.
- Client side rendering is more secure because the server doesn't have to render the page.
- Client side rendering is more scalable because the server doesn't have to render the page.
- The initial page load is slower because it requires downloading all javascript files before rendering the page.


### Server side rendering

- Server side rendering is slower because the server has to render the page.
- Server side rendering renders HTML pages on the server before sending them to the client.
- The initial page load is faster since it sends a fully rendered page to the client.
- Server side rendering is more SEO friendly because it sends a fully rendered page to the client.
- Server side rendering is more secure because it adds an extra layer of validation to the app. (useful for forms)