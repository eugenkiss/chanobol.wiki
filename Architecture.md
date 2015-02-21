  [U+2020]: https://github.com/JakeWharton/u2020
  [API]: https://github.com/4chan/4chan-API
  [Build Types]: http://tools.android.com/tech-docs/new-build-system/user-guide#TOC-Build-Types
  [Nine Old Androids]: http://nineoldandroids.com/
  [Dagger]: http://square.github.io/dagger/
  [Bindable Adapter]: https://twitter.com/jakewharton/status/325368867109076993
  [Ion]: https://github.com/koush/ion/
  [Support]: http://developer.android.com/tools/support-library/index.html
  [RecyclerView]: https://developer.android.com/reference/android/support/v7/widget/RecyclerView.html
  [iosched]: https://github.com/google/iosched

This section gives a broad overview of the code, some (non-obvious) code design
decisions and the reasons for the application of some libraries. There are many
more decisions, of course, which can be found by studying the code or the [[FAQ|FAQ]].
I tried to follow good practices to the best of my knowledge. As pure Android 
development without the help of libraries is often relatively tedious I employ 
useful libraries where possible.

The high-level code structure is very much inspired by [U+2020][]. There is a
debug and a release [build type][Build Types]. The debug build type has a mock
mode just like [U+2020][] where server requests are mocked to return data from
the debug build type's assets folder. Instead of a debug drawer like in
[U+2020][] Chanobol employs a debug preference activity which can be openend
from the drawer. Dependencies are injected with [Dagger][]. Chanobol has an
`AppModule` which contains application-level or rather global dependenices and
an `ApiModule` for server-related dependencies. The debug build type overwrites
some module definitions in `DebugAppModule`. Where it makes sense
[`RecyclerView`][RecyclerView] is used in place of `ListView` or `GridView`
which has several advantages like better scrolling performance and more precise
scrolling information. In the vein of [The Google I/O 2014 Android App][iosched]
Chanobol employs an activity-based drawer layout. With [Ion][] 4Chan's [API][]
is mapped to the interface `ChanService` in the `api` package. On top of that,
Ion takes care of loading and caching images.

<sub>
A constraint I set is that Chanobol must be runnable on API Level 9 to see what
kind of workarounds are needed and what pitfalls there are for developing an
Android application that is backwards compatible. That is the reason for the
[`com.android.support:`*X*][Support]-dependencies as well as the dependency on
[Nine Old Androids][].
</sub>