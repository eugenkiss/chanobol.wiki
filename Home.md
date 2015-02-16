This is also an open-source 4Chan Browser: https://github.com/Floens/Clover
Might make sense to find out how they do certain things.

Notes
=====

* I wonder, is there a possibility to catch a crash (NPE) in an activity and only finish the offending activity but not the others in the backstack? The `ImageActivity` sometimes crashes for out of memory reasons or because the image is just too big or because of deep zoom. But it would suffice if the `ImageActivity` simply would not open. There is no need to crash the entire app and force a restart...
 

FAQ
===

##### Why activities over fragments? 

The title of this question used to be "Why fragments over activites" and the answer used to be the following.

> It's easier to communicate / pass complex data between fragments than between activites. It's also more natural to use fragments for a navigation drawer based UI. See [these points](https://github.com/futurice/android-best-practices#activities-and-fragments) for a good summary of further general advantages.

While these points are not wrong they don't talk about the downsides to fragments either. I had to use many workarounds to treat fragments like activities for Chanobol's drawer-based app structure. Granted, the workarounds were manageable—until I tried to incorporate Lollipop transitions. The gymnastics I had to do to make them work with my fragment-based app structure were unbelievable and the final result was thin. So I decided to switch to an activity-based app structure and drawer layout like [iosched](https://github.com/google/iosched). Yes, providing arguments to activities involes a lot of scaffolding and there are other disadvantages. But all in all the resulting code and UI became *much* nicer as many problems and workarounds simply vanished.

##### Why not a view based MVP approach?

Mainly, I simply did not find enough example MVP projects to be convinced that it is really a better approach. I'm not against it but I must see the *concrete* advantages for Chanobol to be convinced and it's not the case yet.

##### Why Dagger?

Maybe the question that should come before is "Why Dependency Injection"?:
* http://www.eugenkiss.com/b/dependency-injection/

Some concrete points for Dagger:
* https://www.reddit.com/r/androiddev/comments/2vwmym/what_advantages_does_dagger_provide/coluz4k

##### Why Ion over Picasso for Chanobol?

##### Why Ion over Retrofit for Chanobol?

##### Why Ion over OkHttp for Chanobol?