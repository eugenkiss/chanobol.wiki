This is also an open-source 4Chan Browser: https://github.com/Floens/Clover
Might make sense to find out how they do certain things.

FAQ
===

##### Why fragments over activites? 

It's easier to communicate / pass complex data between fragments than between activites. It's also more natural to use fragments for a navigation drawer based UI. See [these points](https://github.com/futurice/android-best-practices#activities-and-fragments) for a good summary of the general advantages.

That said, after having fought with Fragment transition bugs (see e.g. issue [#61](https://github.com/eugenkiss/chanobol/issues/61)) I wondered if an activity-based drawer layout solution could have certain advantages. Well, I tried it out here: https://github.com/eugenkiss/chanobol/tree/feature/activities. The result is shit and slow although the transition mostly works reliably. Still, the initial transition delay is really slow, communication between activities is shit and so is an activity-based drawer layout. On the other hand, Google's IO app apparently works this way and the other Google Apps (Play Games, Newsstand etc.) clearly have (mostly) good transitions. I'd love to see their solution. I'll probably disable all the transitions I've worked into the app but make them optionally activatable. I hope in the future most glitches and bugs will be ironed out in Android and best practices will emerge so that I can someday activate transitions again.

Until then I'll stay with fragments. I had to apply some horrible bandaids in the code due to fragment bugs and the fact that I treat the fragments like full blown activities. With a bit time for abstraction and refactoring work this can be improved and almost all of these bandaids can be put into "framework" classes. That means don't look at that framework code because *there be dragons* unless you actually want to improve it instead of simply complaining. If you really want to contribute I'll gladly help and answer questions of course.

##### Why a fragment based approach over a view based MVP approach?

The main reason is that I did not find out if there is something akin to shared element transitions between views. Plus, I simply did not find enough example MVP projects to be convinced that it is really a better approach. If somebody shows me *concretely* the advantages for Chanobol I'm not against it but it must be convincing and *concrete*.

##### Why static factory methods for fragment creation? 
Actually, I could have used non-static constructors as well. Many arguments you can find in favor of factory methods for fragments are not convincing at all. In the end, it makes no substantial difference either way, it is more a matter of personal preference.

##### Why Dagger?

##### Why Ion over Picasso for Chanobol?

##### Why Ion over Retrofit for Chanobol?

##### Why Ion over OkHttp for Chanobol?

##### Is `UiModule` really necessary?
Actually no.

##### Why no Lollipop transitions?