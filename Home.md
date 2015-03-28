  [Chanu]: https://github.com/grzegorznittner/chanu
  [Clover]: https://github.com/Floens/Clover
  [Play]: https://play.google.com/store/apps/details?id=anabolicandroids.chanobol.reallysfw
  [NSFW]: https://github.com/eugenkiss/chanobol/releases

Chanobol is a 4Chan reader app for Android inspired mainly by [Chanu][] but also by [Clover][] and by the great post designs of Montanax's [Miko](https://github.com/Montanax/Miko). Chanobol adopted parts of Clover's nice-to-read source code for specific functionalities.
Get the SFW version on the [Play Store][Play] or the unrestricted from [here][NSFW].

For more information check out the following pages.

* [[Motivation|Motivation]]
* [[Architecture|Architecture]]
* [[Notes|Notes]]
* [[FAQ|FAQ]]


Status
------

Chanobol is work in progress and currently offers a read-only 4Chan browsing
experience. I am very happy to accept pull requests for new features or
improvements (I don't expect them to be perfect or anything like that)! I have already created a [bunch of issues](https://github.com/eugenkiss/chanobol/issues) 
which you could take as a starting point.

Mockmode currently is not really working, see issues
[#34](https://github.com/eugenkiss/chanobol/issues/34) and
[#47](https://github.com/eugenkiss/chanobol/issues/34).

I'm currently studying Clover's source code. It's pretty good. He uses some solutions that I also arrived at (to need), like ThreadManager (not yet pushed).

Implementing the watchlist lead to a huge refactoring need and was much more subtle and complex than anticipated. Still, on 29th March it should be ready.