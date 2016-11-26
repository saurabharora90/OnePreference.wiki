The library also provides a couple of convenience methods which allow you to dynamically add and remove headers and fragments depending on the app state. This might be useful, for example, in cases where you would like to change the preferences available depending on whether the user is logged in or not.

* `BaseOnePreferenceActivity#touchUpHeadersBeforeDisplay(List<Header> targets)`: Provides the subclasses with an opportunity to alter (remove/add/edit) the list of `Header` and the corresponding `BaseOnePreferenceFragment` that will displayed.

* `BaseOnePreferenceActivity#invalidateHeaders()`: Call when you need to change the headers being displayed. Will result in the list being repopulated and `touchUpHeadersBeforeDisplay(List)` being called before being displayed again

* `BaseOnePreferenceActivity#isInTabletMode()`: A helper to check if the preferences are being displayed in tablet mode.