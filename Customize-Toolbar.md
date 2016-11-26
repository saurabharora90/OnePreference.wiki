The out of box solution, `OnePreferenceActivity`, uses a toolbar at the top of the page and sets it as the action bar. The library provides a few options to control the look and feel of the toolbar.

You can customize the style of the toolbar by setting the 
> onePref_toolbarStyle

theme for the `OnePreferenceActivity`

You can also control the title, back arrow and the up state for the toolbar. The `OnePreferenceHelper`provides multiple methods to launch the `OnePreferenceActivity`

* `static void startActivity(@XmlRes int headerRes, String title, Activity callingActivity)`: Allows you to set the title of the page that will be displayed on the toolbar

* `static void startActivity(@XmlRes int headerRes, String title, boolean showBack, Activity callingActivity)`: Set the title and control the visibility of the back arrow (uses `ActionBar#setDisplayHomeAsUpEnabled(true)`).

* `static void startActivity(@XmlRes int headerRes, String title, boolean showBack, @DrawableRes int upIcon, Activity callingActivity)`: Allows you to set the title, show the back arrow and customise the up navigation icon