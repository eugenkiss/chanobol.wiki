This is also an open-source 4Chan Browser: https://github.com/Floens/Clover
Might make sense to find out how they do certain things.

FAQ
===

##### Why fragments over activites? 

~~It's easier to communicate / pass complex data between fragments than between activites. It's also more natural to use fragments for a navigation drawer based UI. See [these points](https://github.com/futurice/android-best-practices#activities-and-fragments) for a good summary of further general advantages. Additionally, my experiments for Chanobol proved that adding another fragment as a new full-screen element is way faster than adding another activity (e.g. when clicking on an image and wanting to have it go full-screen) which results in better responsiveness of the app.~~

~~That said, after having fought with fragment transition bugs (see e.g. issue [#61](https://github.com/eugenkiss/chanobol/issues/61)) I wondered if an activity-based drawer layout solution could have certain advantages. Well, I tried it out [in a branch](https://github.com/eugenkiss/chanobol/tree/feature/activities) where I replaced `ImageFragment` with an `ImageActivity`. The result is suboptimal at best although the transition *mostly* works reliably. Still, the initial transition delay is really slow and the transition stutters often, passing data to activities is limiting and full of boilerplate and an activity-based drawer layout seems to be worse than a fragment-based one. On the other hand, Google's IO app apparently works this way (activity-based drawer layout) and the other Google Apps (Play Games, Newsstand etc.) clearly have (mostly) glitchfree transitions. I'd love to see their solution. I hope in the future most glitches and bugs will be ironed out in Android and best practices will emerge so that I can someday activate transitions again.~~

I'm currently yet again going for the activity-based navigation drawer approach and it seems to work really well after all. Somehow after having restarted my Nexus 7 almost all the glitches/slowness/problems that I encountered went away. iosched-style here I come!

##### Why a fragment based approach over a view based MVP approach?

The main reason is that I did not find out if there is something akin to shared element transitions between views per se (and not activities or fragments). Plus, I simply did not find enough example MVP projects to be convinced that it is really a better approach. I'm not against it but I must see the *concrete* advantages for Chanobol to be convinced and it's not the case yet.

##### Why static factory methods for fragment creation? 

Actually, I could have used non-static constructors as well. Many arguments you can find in favor of factory methods for fragments are not convincing at all. In the end, it makes no substantial difference either way, it is more a matter of personal preference. The main point is to put the non-transient arguments in a bundle which could also be done in a non-static constructor. The "real" construction of a fragment happens in `onActivityCreated` anyway.

##### Why Dagger?

##### Why Ion over Picasso for Chanobol?

##### Why Ion over Retrofit for Chanobol?

##### Why Ion over OkHttp for Chanobol?

##### Is `UiModule` really necessary?
Actually no.

##### Why no Lollipop transitions?