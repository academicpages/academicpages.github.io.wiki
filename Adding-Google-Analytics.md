In order to track engagement with your site, you may wish to add Google Analytics. After following the [steps provided by Google](https://developers.google.com/analytics) to setup your Google Analytics account, you need to make the following changes to your site:

In `/_layouts/default.html`, replace the code after `<head>` with:

```html
{% include analytics.html %}
{% include head.html %}
{% include head/custom.html %}
```

Next, replace all the things in `/_includes/analytics.html` with your tag script like:

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=YOUR_TAG"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  <!-- end custom analytics snippet -->
  gtag('config', YOUR_TAG');
</script>
```

Where `YOUR_TAG` is the tag provided to you by Google, additional tips for the Google Analytics TAG can be found in [Google's FAQ](https://support.google.com/analytics/answer/9539598).