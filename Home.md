## UI Components

Wear OS by Google

}```
Discussion

- Vertical Layout:

  <LinearLayout  xmlns:android="http://schemas.android.com/apk/res/android"
  ​	``// Retrieves the tools 
  ​	  xmlns:tools="http://schemas.android.com/tools"
  ​	  // Sets default height and width to depend on a parent
  ​	  android:layout_width="match_parent" 
  ​	  android:layout_height="match_parent"
  ​	  // Sets default orientation to vertical
  ​	  android:orientation="vertical">  
  ​		// Sets text for app face
  ​	  <TextView  android:id="@+id/text"  
  ​		  android:layout_width="wrap_content"  
  ​		  android:layout_height="wrap_content"  
  ​		  android:text="@string/hello_square"  />  
  ​	</LinearLayout>
``
  Discussion

- Dismissing Activities:

```java
	public class SwipeDismissFragment extends Fragment {
		private final Callback mCallback =
			new Callback() {
				@Override
					public void onSwipeStart() {
					// optional
				}
				@Override
					public void onSwipeCancelled() {
					// optional
				}
				@Override
				public void onDismissed(SwipeDismissFrameLayout layout) {
					// Code here for custom behavior such as going up the
					// back stack and destroying the fragment but staying in the app.
				}
      };
	@Override
	public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
		SwipeDismissFrameLayout swipeLayout = new SwipeDismissFrameLayout(getActivity());
		// If the fragment should fill the screen (optional), then in the layout file,
		// in the android.support.wear.widget.SwipeDismissFrameLayout element,
		// set the android:layout_width and android:layout_height attributes
		// to "match_parent".
		View inflatedView = inflater.inflate(R.layout.swipe_dismiss_frame_layout, swipeLayout, false);
		swipeLayout.addView(inflatedView);
		swipeLayout.addCallback(mCallback);
		return swipeLayout;
		}
	}
```

Discussion

- Watch Face Complications
- Stand Alone Functionality

Wear 1.0 -> wear 2.0 darker color palette :14
helps with battery life for oleds
suggests developers to adopt vertical layouts
reserve horizontal swipe for activity dismissal :36
new user interface components :43
wearable action drawer
screen
wearable nav drawer
content view
wearable recycler view
more on the material design for android wear site
watch face complications :56
if want to display data from another app they need a 1-1 agreement in both business and technical terms
alleviation: complications api
complications watch term: areas of watch face that display info (other than time) 1:57
ex. date, phases of the moon
extended concept to smartwatches
allows for any app to publish data for watch faces
watch faces can be made to view the data that fits their style
helps user engagement and mindshare
helps watch face makers add utility
can have watch face with data utilities they need
more in dev documentation
stand alone functionality 2:06
before required phone app to communicate with the cloud
in 2.0 apps can access the internet without the corresponding phone app installed on their phone
allows use with other ecosystems as there is no dependency on android (like an iphone)
app distribution 2:30
google play store on watch
users can download apps directly