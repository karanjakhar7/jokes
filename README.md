# Random joke button

A static HTML and JavaScript experiment in fetching a JSON response and updating the page when a button is clicked.

Open `index.html`. The handler in `index.js` requests the ICNDB random-joke endpoint and reads `value.joke`. The original service may be unavailable. A local mock with the response `{"value":{"joke":"A tiny test joke."}}` lets you check the rendering separately.

The current filter retries a rejected result. A useful next step is to bound retries and show a friendly message if the service returns an error or an unexpected response.
