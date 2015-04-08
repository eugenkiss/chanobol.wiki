This page gathers situations that I want to test once the testing infrastructure is ready.

* Does quickly clicking in succesion on reply, quote, board, thread, image etc. lead to only one instantiation of a new thing (activity/fragmen)?
* Does a successful new posting lead to a new post being added to the currently viewed thread?
* Do the cached thumbnails do not get lost when no internet connection and scrolling post list? Do other cached pictures do not get lost when no internet connection? (should test more of these internet connection edge cases)
* Do the thread ordering options really work (bump, replies/image count, date)?
* Does clicking on reply link open correct reply fragment? Analogous tests for other happy path interactions.
* Test dead thread handling (e.g. a refresh for a dead thread should not clear the existing ones but an indication that it's dead should be shown, especially important for watchlist)
* Test configuration changes
* Test background updating, see [#179](https://github.com/eugenkiss/chanobol/issues/179)
* Test what happens if an activity get null (or otherwise invalid) arguments (e.g. board is null for ThreadsActivity) and expect a helpful error message with a graceful shutdown or simply a sensible ignoring/default value of the null parameter.
* Test what happens if the returned watchlist thread is null.
* Test if large threads crash the app. See https://github.com/eugenkiss/chanobol/commit/f9ba58c20421a74f472ecb76bcdb13e85a9f5f8d
* Test if adding pictures while in MediaActivity doesn't crash it. See https://github.com/eugenkiss/chanobol/commit/5e1f44324525fb21233c698b888bbd71752d9921

Regressions
* Does a refresh in PostsActivity lead to new posts being added?