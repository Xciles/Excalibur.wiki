# Scrollviews in IOS

Scrollviews on iOS are always tricky, I've seen many developers gettings stuck on a UIScrollView with a dynamic width and height.

1. **Drag **the Scroll View** from the object library to the **View**.
2. Set scroll view constraint (top, bottom, leading and trailing) as (0,0,0,0).

![](https://cdn-images-1.medium.com/max/1600/0*B4nKd9PR_EJbkO7L.png)

3. Now update the frame.
4. Now we require a content view for the scroll view.
5. Drag a UIView or a UIStackView to the scroll view.
6. Set the inner view constraint (top, bottom, leading and trailing) as (0,0,0,0).

![](https://cdn-images-1.medium.com/max/1600/0*B4nKd9PR_EJbkO7L.png)

7. You should now have a hierarchy like this: view -> scroll view -> content view

![](https://cdn-images-1.medium.com/max/1600/0*y4qRc4wtjMIgAgBS.png)

**Most important step**

8. Our content view must have a **equal width and equal height** with the parent view

![](https://cdn-images-1.medium.com/max/1600/0*L2wDJ4Cs-G6smbDj.png)

9. Now select the **height constraint** of the **content view** and set the **priority** to **250**.
8. Congratulations, you're done. You can now design your view with any height.


***


**Need more help**:

[https://robkerr.com/configuring-uiscrollview-in-a-storyboard-d579706b2591](https://robkerr.com/configuring-uiscrollview-in-a-storyboard-d579706b2591)

[https://medium.com/@pradeep_chauhan/how-to-configure-a-uiscrollview-with-auto-layout-in-interface-builder-218dcb4022d7](https://medium.com/@pradeep_chauhan/how-to-configure-a-uiscrollview-with-auto-layout-in-interface-builder-218dcb4022d7)

[https://www.c-sharpcorner.com/article/create-a-scroll-view-in-xamarin-ios/](https://www.c-sharpcorner.com/article/create-a-scroll-view-in-xamarin-ios/)

[https://github.com/xamarin/recipes/tree/master/Recipes/ios/content_controls/scroll_view/use_a_scrollview](https://github.com/xamarin/recipes/tree/master/Recipes/ios/content_controls/scroll_view/use_a_scrollview)

_Xamarin forms_ : 
[https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/layouts/scroll-view](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/layouts/scroll-view)