### Intro

This documentation goes over the basic and advanced functionality of Rob Romig's new historical blog.

For the purposes of this draft, I will replace the to-be-determined blog name for romig.

### How to make a new post

Log in to the blog at `blogs.registerguard.com/romig/admin`

Create a new post. For average use, this is the basic workflow:

* Add title
* Update post author 
* Create/add categories (Should be only a few consistent categories. For example: From the archive, This day in history, Know your city, Then & now, Mystery photos)
* Add tags (Search terms, separated by comma, that describe your post. For example: Oregon, Duck, football, Pac-12, eugene)
* Switch to Text editor

![visual-text](https://cloud.githubusercontent.com/assets/4853944/6829852/5c095202-d2d3-11e4-9e80-3154bd0fe130.gif)

* Enter blog content
* Add inline images using the 'Add Media button'
  * Upload/select image
  * The metadata Description (read: caption info) comes in as Description. Move this description to the Caption field, this is the field that will display the caption on the page. The Description field will not display on the page.
  * Image set up
    * Full-width images: set Alignment to Center, Link To None and Size Large 980 wide
    * Inline small images: set Alignment to Left or Right, Link to None and Size Medium 300 wide
  * Click Insert into post
* Save Draft and Preview
* Make necessary edits and Publish.

### Adding an embed (YouTube)

To add embedded content like a YouTube video go and get the embed code, usually an `iframe` such as: 

```
<iframe width="1280" height="720" src="https://www.youtube.com/embed/eacGuG660_A?rel=0" frameborder="0" allowfullscreen></iframe>
```

Paste that code into your blog post **using the text editor** where you would like it to go. Then you will need to wrap it in a `div` with an `mm` class. In other words, put `<div class="mm">` in front of the `iframe` and close it with `</div>` after. 

It should look like this:

```
<div class="mm">
<iframe width="1280" height="720" src="https://www.youtube.com/embed/eacGuG660_A?rel=0" frameborder="0" allowfullscreen></iframe>
</div>
```

This will allow the iframe to respond to different screen sizes. If you do not add this `div` then the YouTube video will not respond to different screen sizes.

### Visual vs. Text editor

I would suggest using the Text editor for most things. The best analogy I can offer is that the Visual editor is like shooting auto on a DSLR, and Text is like shooting on manual. It offers greater control and does less behind the scenes.

More times than not there will be very little difference in experience, besides seeing WordPress short codes like...

```
[caption id="attachment_13527" align="aligncenter" width="980"]<img src="http://blogs.registerguard.com/staging/files/2015/03/Paris15_CD2_7303_20150123-980x653.jpg" alt="XXX Scenes from Paris, France." width="980" height="653" class="size-large wp-image-13527" /> Scenes from Paris, France.[/caption]
```

... instead of seeing the photo in the visual editor.

A more apt analogy may be Visual : Automatic :: Text : Program or Shutter/Aperture Priority.


### Featured images

I would suggest not using featured images and instead use inline images because inline images offer more flexibility in styling. 

However, if you do have an image that you want to use as featured that is fine, just be sure not to also use that image in the post content.

### Long posts

If you have a longer-than-average post and you don't want all of it showing up on the home page of the blog then you Insert Read More tag. Find a good point to break your post and click between those paragraphs. In the option buttons above the editor click "Insert Read More tag".

![readmore](https://cloud.githubusercontent.com/assets/4853944/6833941/d3c3db54-d2ed-11e4-92c5-ed7793fa9aea.gif)

## First-time set up

When you first set up your blog there will be some settings to adjust. These will only need to be done once unless you want to tweak them later.

#### Number of posts on home page of blog

* Settings > Reading
* "Blog posts show at most: [10]"

#### Side bar Widgets

* Appearance > Widgets
* Drag over/delete widgets that you want to edit
  * Categories
  * Text (basic HTML for links, example text below)
```
<ul>
  <li class="cat-item"><a href="LINK">About</a></li>
  <li class="cat-item"><a href="LINK">Submit your historical photos</a></li>
  <li class="cat-item"><a href="LINK">Lane County Historical Society</a></li>
  <li class="cat-item"><a href="LINK">A test link</a></li>
</ul>
```
