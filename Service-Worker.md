# What is a service worker?

A service worker is something tat runs in the background of a web application and enables features like caching or offline functionality. This way you can also have some sort of control over the speed of your application, because you can decide that certain items will get pre-installed. Everytime the user visits your website, something is already pre-installed, which can make your app quicker, because you need to install less things in the long run.

# How does it work?

I have the following code in my `service-worker.js`.

```
// src: https://stackoverflow.com/questions/55925496/pwa-best-practice-web-or-local-fonts/66132921#66132921

self.addEventListener("install", function (e) {
	e.waitUntil(
		caches.open("my-website-name").then(function (cache) {
			return cache.addAll([
				"/manifest.json",
				"/fonts/work-sans-v18-latin-regular.eot",
				"/fonts/work-sans-v18-latin-regular.svg",
				"/fonts/work-sans-v18-latin-regular.ttf",
				"/fonts/work-sans-v18-latin-regular.woff",
				"/fonts/work-sans-v18-latin-regular.woff2",
				"/scripts/main.js",
				"/images/offline.png",
				"/",
				"/index.html",
				"/style/style.css",
				"/style/variables.css",
			]);
		})
	);
});
self.addEventListener("fetch", function (event) {
	event.respondWith(
		caches.match(event.request).then(function (response) {
			return response || fetch(event.request);
		})
	);
});


```

## Explanation

- The `self.addEventListener("install", function (e) {` is triggered when the service worker is first installed.
- The `	e.waitUntil(` (waitUntil) method ensures that the service worker will stay active on the background and doesn't become idle until the cache has been "filled" with the assigned files.
- The `caches.open("my-website-name").then(function (cache) {` (caches.open) method creates a new cache called "my-website-name".
- The `return cache.addAll([` (cache.adAll) method adds a list of files to the cache.
- The `self.addEventListener("fetch", function (event) {` event listener is triggered whenever the web app attempts to fetch a resource.
- The `event.respondWith(` (respondWith) method is used to intercept the request and provide a response.
- The `caches.match` method checks if the requested resource is in the cache.
- In `return response || fetch(event.request);`: If the resource is in the cache, it is returned, otherwise the resource is fetched using the `fetch` method.
