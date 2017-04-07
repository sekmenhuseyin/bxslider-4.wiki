# The Responsive jQuery Content Slider

1. <a href="#purpose">Why should I use this slider?</a>
1. <a href="#how">How to install bxSlider?</a>
1. <a href="/Options">Configuration options</a>
1. <a href="/Callbacks">Callbacks</a>
1. <a href="/Methods">Public methods</a>
1. <a href="/Changelog">Changelog</a>

<a name="purpose" />
## Why should I use this slider?

* Fully responsive - will adapt to any device
* Horizontal, vertical, and fade modes
* Slides can contain images, video, or HTML content
* Advanced touch / swipe support built-in
* Uses CSS transitions for slide animation (native hardware acceleration!)
* Full callback API and public methods
* Small file size, fully themed, simple to implement
* Browser support: Firefox, Chrome, Safari, iOS, Android, IE7+
* Tons of configuration options

<a name="how" />
## How to install

### Step 1: Link required files

First and most important, the jQuery library needs to be included (no need to download - link directly from Google).

Next, download the package from this site and link the bxSlider CSS file (for the theme) and the bxSlider Javascript file.

```javascript
<!-- jQuery library (served from Google) -->
<script src="//ajax.googleapis.com/ajax/libs/jquery/1.8.2/jquery.min.js"></script>
<!-- bxSlider Javascript file -->
<script src="/js/jquery.bxslider.min.js"></script>
<!-- bxSlider CSS file -->
<link href="/lib/jquery.bxslider.css" rel="stylesheet" />
```

### Step 2: Create HTML markup

Create a &lt;ul class="bxslider"&gt; element, with a &lt;li&gt; for each slide.

Slides can contain images, video, or any other HTML content!

```javascript
<ul class="bxslider">
  <li><img src="/images/pic1.jpg" /></li>
  <li><img src="/images/pic2.jpg" /></li>
  <li><img src="/images/pic3.jpg" /></li>
  <li><img src="/images/pic4.jpg" /></li>
</ul>
```

### Step 3: Call the bxSlider

Call .bxslider() on &lt;ul class="bxslider"&gt;.

Note that the call must be made inside of a $(document).ready() call, or the plugin will not work!

```javascript
$(document).ready(function(){
  $('.bxslider').bxSlider();
});
```

Check the examples and FAQs for more information on installation and customization
