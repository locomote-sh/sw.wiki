# What should happen

When a PWA is installed to a device's home screen, the following should happen:

* The service worker component remains installed and activated, and the same service worker installation is used by the installed home screen (i.e. there is no separate install + activate cycle when the PWA is installed to home);
* The data and cache already setup by the service worker (i.e. cached files + populated IndexedDB instances) should be available for use to the installed PWA.

What _actually_ happens on iOS is:

* The service worker component **is** reused, as expected, but -
* The data and cache from the web browser **are not** reused.

This has been reported as an issue in https://bugs.webkit.org/show_bug.cgi?id=190269

This causes a major problem, as it means the PWA will probably break when the user does the following:

* Views PWA in web browser (files + data downloaded and cached by service worker whilst running);
* Saves PWA to home screen;
* Only opens PWA from home screen when a network connection is not available;
* Because data & cache haven't been carried over from the web browser, no files or data are available and PWA fails to launch.

As things stand, not a lot can be done to alleviate this problem.
The bug is reportedly resolved, but developers are still reporting this as a problem in recent iOS versions (as of 2019-06-06).

## Additional impact on Locomote

This buggy behaviour had an additional impact on Locomote's query API.
The query API is dependent on the service worker lifecycle to ensure proper operation;
specifically, query requests are only handled by the service worker after it has fully activated, activation only completing once a content refresh cycle has been completed.
If a query is handled by the service worker before the first refresh then it is querying an empty or partially filled file DB, and so won't give correct results.
During normal operation this is not a problem; query requests are sent to the remote server and only handled locally after the first refresh.
But the iOS bug described above means that, when a PWA is first launched from the home screen, the service worker handles any query request (because it thinks it is fully activated) despite the local file DB being in a non-initialized, pre-refresh state; consequently, any query requests made immediately after the first launch of a PWA from the home screen can give incorrect results.

A workaround has been placed into the code at the following points in the code:
* https://github.com/locomote-sh/sw/blob/master/src/origin.js#L58
* https://github.com/locomote-sh/sw/blob/master/src/refresh.js#L145

Basically, the workaround involves inserting a special record with a primary key (path) of `.locomote/synced` after the file DB has been refreshed.
The query code in the service worker checks for the presence of this record before executing a query, and if the record isn't found then sends the query request to the remote server instead.
This change ensures correct query results in the scenario described above, *provided* that a network connection is available; when a connection is not available then the query request will fail, but as outlined above, this is part of a larger problem in that case.

[TODO: splashscreen loading]