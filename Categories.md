_This page is closely related to creating new posts and is meant to be read after the document on creating new posts so you may want to start there._

***

All posts beside Features will require you to choose a category (Features posts are all categorised as Features). In the post creation page of Events, Opportunities and Directories, you will find a drop down box labeled "Categories" and will provide you with a few preset categories to choose from. It is expected that in most cases, those categories should suffice for all posts that will be created so make sure you choose one most relevant.

In the rare case where a new category must be created, you will need to edit it in the Custom Fields section found near the bottom of the left panel of the control panel. You will find in there four Field Groups, the "Test" field group is just for testing purposes and you can safely ignore it. The other three field groups should be of more interest to you. Clicking on any of the field groups will take you into the page where you can edit the categories available to each of the post types. Immediately under the field group title, you will find a list table with only one entry titled "Category", clicking on it will open the editor to let you edit the categories.

The only field you need to edit in order to add or remove categories is the "Choices" field. To create a new category, on a new line put in the value you want the category's URL to take (no need to take out spaces or escape characters) followed by a colon (:), followed by the value the choice in the control panel should be. For example, in Events Categories, you will find that the Choices field is as follows:

```
Futures : Futures Event
UAL : UAL Event
External : External Event
```

Which means the label in the control panel when you create a new Events posts will show three choices:

```
Futures Event
UAL Event
External Event
```

Where on the front end posts under the category "Futures Event" will be accessible under the URL `http://ualfutures.studio/#media/events/category=futures`. **Note:** For Events please do not include the word events right before the colon or somewhere on the front end you will end up with something that says `XYZ Event Event`. The other post types have no such restriction.

However, please refrain from editing, removing or deleting any existing field groups or categories unless you are certain there's no posts under it.
