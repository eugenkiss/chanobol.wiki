  [U+2020]: https://github.com/JakeWharton/u2020
  [Chanu]: https://github.com/grzegorznittner/chanu

First and foremost Chanobol is a learning project for me to get more
familiar with Android development. A 4Chan app seemed like a fruitful
undertaking in that respect.

Second, I wanted to create an optimized [Chanu][] for my very own user behavior.
Although I find Chanu great there are a couple of tiny things I do not like
about its UI:

* There is no up button on the thread view in Chanu. This turned out
  to be problematic for me due to the way I was holding my Nexus 7.
  Chanobol has an up button on the thread view which makes it easier
  for me to return to the catalog view.
* Chanu apparently has this automatic refresh feature on the catalog
  view where it refreshes the catalog periodically which leads to
  a reordering of the catalog entries. It is a bit aggravating for me
  because I did not initiate this reordering and a thread I want to
  click on may suddenly disappear and reappear in a different position.
  Chanobol still has an automatic refresh feature. However, it does not
  reorder the catalog entries. This only happens on a manual refresh.
* The replies dialog, i.e. the one where all replies to a specific post
  can be read, is not easily dismissable from the top of the screen in Chanu if
  the dialog fills the screen. In Chanobol, when the replies dialog is shown,
  the toolbar remains visible and has an up button. Furthermore, Chanobol's UI
  for viewing replies is different in that it is possible to have a stack of
  replies dialogs whose entries can be dismissed individually or all at once.

Why did I open source Chanobol?

* *To learn from others*. I hope that people will solve some
  of the problems in the code or from the issues where I did not find a good solution
  and thus I will learn how to solve such a problem in the future.
* *To get help*. I hope that people will improve things in areas
  where I am not strong like, for instance, the (graphical) design of the
  application.
* *To share*. Maybe people will find this project useful as it
  is, among other things, a non-demo application of concepts from [U+2020][].