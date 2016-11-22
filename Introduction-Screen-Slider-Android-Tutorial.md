#Introduction Screen Slider Android Tutorial
### This tutorial will give you an idea to create introduction screens for your app by using View Pager

## Define all dependencies in your app build gradle file
    compile 'me.relex:circleindicator:1.2.2@aar'  //Required to show on which screen you are.
    compile 'de.hdodenhof:circleimageview:2.1.0'  //Show your image in circle
    compile 'com.android.support:design:24.2.1'   //design libs

## Get started activity have View Pager and set adapter in view pager in onCreate Method.

        mGetStartedViewPager = (ViewPager) findViewById(R.id.getStartedViewPager);
        //Initialize adapter which will generate views for all three screens.
        mPagerAdapter = new GetStartedPagerAdapter(getSupportFragmentManager());
        //Set adapter in View Pager to show pages.
        mGetStartedViewPager.setAdapter(mPagerAdapter);

### Also setting dot indicator.
     //Also set dot indicator with View Pager.
       mIndicator.setViewPager(mGetStartedViewPager);

### GetStartedPagerAdapter under adapter package is subclass of FragmentPagerAdapter when you have fixed number of screens you can use FragmentPagerAdapter.

### GetStartedFragment is subclass of fragment is and called from adapter and a page number is passed from it to identify on which page is called so properties can be set based on page.

     switch (mPage) {
            case 0: {
                mGetStartedFragmentRelativeLayout.setBackgroundColor(ContextCompat.getColor(getContext(),           R.color.getStartedScreen1BgColor));
                mGetStartedCircleImageView.setImageDrawable(ContextCompat.getDrawable(getContext(), R.drawable.one));
                mTitleTextView.setText(getResources().getString(R.string.title_1));
                mGetStartedTextView.setText(getString(R.string.text_1));
                break;
            }
            case 1: {
                mGetStartedFragmentRelativeLayout.setBackgroundColor(ContextCompat.getColor(getContext(), R.color.getStartedScreen2BgColor));
                mGetStartedCircleImageView.setImageDrawable(ContextCompat.getDrawable(getContext(), R.drawable.two));
                mTitleTextView.setText(getString(R.string.title_2));
                mGetStartedTextView.setText(getString(R.string.text_2));
                break;
            }
            case 2: {
                mGetStartedFragmentRelativeLayout.setBackgroundColor(ContextCompat.getColor(getContext(), R.color.getStartedScreen3BgColor));
                mGetStartedCircleImageView.setImageDrawable(ContextCompat.getDrawable(getContext(), R.drawable.three));
                mTitleTextView.setText(getString(R.string.title_3));
                mGetStartedTextView.setText(getString(R.string.text_3));
                break;
            }
