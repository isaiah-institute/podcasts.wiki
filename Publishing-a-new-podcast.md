File setup
==========

1. Copy one of the existing podcast XML files (e.g. `isaiah-explained.xml`), and substitute the appropriate values.
    - Set the category to a hyphenated name that you'll include in future posts you'll create.
2. Create a new directory under `_posts` to hold the episodes you'll be creating.
3. Create `.markdown` files for each new post. Copy the format used in other _posts markdown files.
    - You'll first need to have uploaded and hosted the audio mp3 to link to as the `podcast_link`.
    - The post body after the final `---` separator becomes the description.
4. Add an entry to `index.markdown` for the new podcast.

Testing changes locally
=======================

Before publishing to the world, you can generate the Podcast RSS XML file on your local machine and import it into the Podcasts app to ensure everything looks right. This also avoids a delay during testing while Apple takes its time to publish.

1. [Install Jekyll's dependencies](https://jekyllrb.com/docs/installation/) (e.g. Ruby), and install Jekyll by running `bundle install`, if not already installed. 
2. While in the root of your project, run `jekyll build`
3. Examine the resulting podcast XML file under `_site/`
4. In the Apple Podcasts desktop app, in the File menu, click _Add a Show by URL…_. You can either use an internet URL (like after publishing on GitHub Pages) or a locally-hosted URL that might be started using `python -m SimpleHTTPServer`, which should publish to something (if started in the repo root) like `http://localhost:8000/_site/book-of-mormon-prophecy.xml` and allow you to browse the index page at `http://localhost:8000/_site`.

Publishing the Podcast RSS XML to the web
=========================================

This repository is configured to automatically publish all changes pushed to the master branch. After pushing, you can watch the publication status in the repository's [Pages settings][]. It will be available at https://isaiah-institute.github.io/podcasts/. The individual podcast URL should be linked from there if you updated `index.markdown` correctly.

[Pages settings]: https://github.com/isaiah-institute/podcasts/settings/pages

Hosting
=======

Apple
-----

Our podcasts are published on Apple's Podcasts store.

Manage these at https://podcastsconnect.apple.com

Android
-------

We use https://subscribeonandroid.com to provide a landing page for Android (or desktop) devices.

Unlike Apple, SubscribeOnAndroid does not have any sort of registration. Instead, the URL itself contains the full podcast XML path, which it reads and shows the album art from. Example URL:

    https://subscribeonandroid.com/isaiah-institute.github.io/podcasts/book-of-mormon-prophecy.xml

When they detect the page is opened in a browser, it shows Android app options.  
When they detect the page is opened in a podcast app, it forwards along the XML content.