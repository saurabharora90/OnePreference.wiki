If the default `OnePreferenceActivity` does not suit your needs, then you can provide your implementation by extending from the `BaseOnePreferenceActivity`. It is an abstract class and you would need to implement the following methods.

* `LinearLayout getFragmentContainerForPhone()`: Returns the id of the LinearLayout that will act as a container for the Fragments. The orientation of the LinearLayout should be set to LinearLayout#VERTICAL.

* `int getHeaderFile()`: Get the id of the header file that contains the information about the preference.

* `FrameLayout getFragmentContainerForTablet()`: Returns the id of the FrameLayout that will act as a container for the Fragments.

* `ListView getHeaderListView()`: Returns the ListView that will hold the Header List in tablet mode. In Phone mode, we don't display a separate header list.

* `ArrayAdapter<Header> getHeaderListAdapter(List<Header> headerList)`: Returns the adapter that will be attached to the header ListView. If you want to use the default adapter, then pass an instance to com.sa90.onepreference.adapter.HeaderAdapter