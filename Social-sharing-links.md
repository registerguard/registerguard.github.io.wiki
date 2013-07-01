### [Facebook](http://developers.facebook.com/docs/reference/dialogs/feed/):

**Note:** Line breaks between query string params is just for readability.

```html
<a href="
	https://www.facebook.com/dialog/feed?
	app_id=282040525230053&
	link=[URL TO SHARE]&
	picture=[SMALL THUMBNAIL]&
	name=[ARTICLE TITLE]&
	caption=[ARTICLE CAPTION/DECK]&
	description=[ARTICLE EXCERPT]&
	redirect_uri=[URI AFTER SUCCESSFUL POST]
">LINK TEXT</a>
```

### [Twitter](https://github.com/twitter):


```html
<a href="
	http://twitter.com/?status=[ENCODED STATUS TO SHARE]
">LINK TEXT</a>

### [Google+](https://developers.google.com/+/plugins/share/):

```html
<a href="
	https://plus.google.com/share?url=[URL TO SHARE]
">LINK TEXT</a>
```

For more info and code, see here:

[Socialize (sZ) - Social Sharing Buttons](https://github.com/psullivan6/socialize)