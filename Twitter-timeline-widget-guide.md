## Categories

At this time (June, 2013), there's four types of [Twitter widgets](https://dev.twitter.com/docs/embedded-timelines):

1. [User timeline](Twitter-timeline-widget-guide#user-timeline)
1. [Favorites](Twitter-timeline-widget-guide#favorites)
1. [List](Twitter-timeline-widget-guide#list)
1. [Search](Twitter-timeline-widget-guide#search)

## Javascript

The twitter widget HTML requires the below Javascript to run:

```js
<script>!function(d,s,id){var js,fjs=d.getElementsByTagName(s)[0],p=/^http:/.test(d.location)?'http':'https';if(!d.getElementById(id)){js=d.createElement(s);js.id=id;js.src=p+"://platform.twitter.com/widgets.js";fjs.parentNode.insertBefore(js,fjs);}}(document,"script","twitter-wjs");</script>
```

Because we use Twitter widgets on a regular basis, I've included a variation of the above Javascript into our templates. This means that **you only need the below HTML in order to get a Twitter widget to work on any of our pages**.

## Examples

I've created 4 widgets that can be tailored for us to use on our site. Out of the box, these widgets look like:

### User timeline:

```html
<a 
	class="twitter-timeline" 
	href="https://twitter.com/registerguard" 
	data-widget-id="347149624567558145"
>
		Tweets by @registerguard
</a>
```

### Favorites:

```html
<a 
	class="twitter-timeline" 
	href="https://twitter.com/registerguard/favorites" 
	data-widget-id="347415474230939648"
>
	Favorite Tweets by @registerguard
</a>
```

### List:

```html
<a 
	class="twitter-timeline"
	href="https://twitter.com/registerguard/rg-news" 
	data-widget-id="296722620433440769"
>
	Tweets from @registerguard/rg-news
</a>
```

### Search:

```html
<a 
	class="twitter-timeline" 
	href="https://twitter.com/search?q=%23registerguard" 
	data-widget-id="347514528235397122"
>
	Tweets about "#registerguard"
</a>
```

Note that the value of `data-widget-id` is the code that determines the **default** widget category.

**Important:** It is required to have a `twitter-timeline` class.

## Attributes

Once you have the above code on a page, then you can tailor the attributes to suit your needs.

### Standard attributes:

Attribute | Value
--: | :--
`href` | URI to corresponding, appropriate location in case the widget is temporarily unavailable
`width` | Default width is `520` pixels.
`height` | Default height is `600` pixels.
`data-theme` | `light`
`data-link-color` | `#cc0000`
`data-chrome` | `noheader nofooter noborders noscrollbar transparent`
`data-border-color` | `#cc0000`
`lang` | `en-US`
`data-tweet-limit` | `5`
`data-related` | `benward, endform`
`aria-polite` | `polite`
`data-dnt` | Set to `true` to [opt-out of Twitter tailoring](https://support.twitter.com/articles/20169421).

### Overrides:

Once you've embedded the above HTML onto a page, you can then use the following attributes to override the source timeline:

#### Users:

Attribute | Value
--: | :--
`data-screen-name` | `rgsports`
`data-user-id` | `12345`
`data-show-replies` | `true`

#### Favorites:

Attribute | Value
--: | :--
`data-favorites-screen-name` | `rgsports`
`data-favorites-user-id` | `12345`

#### Lists:

Attribute | Value
--: | :--
`data-list-owner-screen-name` | `registerguard`
`data-list-owner-id` | `12345`
`data-list-id` | `12345`
`data-list-slug` | `rg-march-madness`

#### Search:

At the present time, it is not possible to override search queries.

## Demo

Check out [live code examples here](http://registerguard.github.io/bulldog/build/files/test/twitter-widgets.html).