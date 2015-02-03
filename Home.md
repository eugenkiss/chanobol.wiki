This is also an open-source 4Chan Browser: https://github.com/Floens/Clover
Might make sense to find out how they do certain things.

FAQ
===

##### Why fragments over activites? 
It's easier to communicate / pass complex data between fragments than between activites. It's also more natural to use fragments for a navigation drawer based UI. See [these points](https://github.com/futurice/android-best-practices#activities-and-fragments) for a good summary of the advantages.

That said, after having fought with Fragment transition bugs (see issue #61) I wonder if an activity-based drawer layout solution could have certain advantages. Also, http://corner.squareup.com/2014/10/advocating-against-android-fragments.html seems intriguing but I have my doubts (where are the many projects using mortar/flow?). Then again, maybe it's choose your poison in Android it certainly seems like it.

##### Why static factory methods for fragment creation? 
Actually, I could have used non-static constructors as well. Many arguments you can find in favor of factory methods for fragments are not convincing at all. In the end, it makes no substantial difference either way, it is more a matter of personal preference.

##### Why retaining the activity and fragments on configuration changes instead of recreating?
TODO: Good enough solution, less boilerplate compromises, link to isse

##### Why a fragment based approach over MVP?

##### Why Dagger?

##### Why Ion over Picasso for Chanobol?

##### Why Ion over Retrofit for Chanobol?

##### Why Ion over OkHttp for Chanobol?

##### Is `UiModule` really necessary?
Actually no.