## The critial rendering path

The critical rendering path is the process of rendering a page. This process is divided into 5 steps:

1. Parse HTML
2. Construct the DOM
3. Render tree construction
4. Layout
5. Painting

These steps can also be seen as rendering moments:

1. Navigation begins
2. First paint (first non blank paint on screen)
3. First contentful paint (navigation has successfully started)
4. First meaningful paint (Page's primary content is visible on screen)
5. Visually ready (Page looks nearly done)
6. Time to interactive (Page is fully interactive)
7. Fully loaded (Page is fully loaded)

<br>

For this project I focussed on optimizing the critical rendering path to minimize the total amount of time performing these steps. To do this I mostly made use of the dev tools Lighthouse. I went through several iteractions to improve the performance of the app.

### Client side version

First I tested the performance of the client side version of the app. This version of the app is the original version of the app without any server side rendering. This version of the app already performed very well with the only mayor issue being the use of third-party code(Rive renderer).

<img src="images/lighthouse-og.png" width="600">

<br>

### Server side version - v1

After reworking the original version to be server-side rendered, I ran a Lighthouse test again. I was surprised to find that the actual performance of the app was worse than the client side version. This was mainly due to the fact that the server side version was not yet optimized for performance.

<img src="images/lighthouse-rework-v1.png" width="600">

<br>

### Server side version - v2

After optimizing the server side version of the app by minifying the CSS, I ran a Lighthouse test again. The performance went up by one percent.

<img src="images/lighthouse-rework-v2.png" width="600">

<br>

### Server side version - v3

I tried to continue optimizing the app by getting the third-party code hosted locally. However this seemed to only decrease the performance of the app. I decided to leave the third-party code as is. I also attempted to minify the javascript which did not have any effect on the performance.

For the next Lighthouse test I decided to run the server without the developer live reload tool which increased the performance.

<img src="images/lighthouse-rework-v3.png" width="600">

<br>

I also ran the test in incognito mode so there were no extensions that could affect the performance. This also increased the performance.

<img src="images/lighthouse-rework-v3-incog.png" width="600">

<br>

### Server side version - v4

The last step I took to increase performance was to remove unused files, update the service worker and publish the app. This seemed to improve the performance which now sits at a comfortable 87 percent. I'm quite happy to have reached a point where the performance sits higher than the original client side version.

<img src="images/lighthouse-rework-v4.png" width="600">