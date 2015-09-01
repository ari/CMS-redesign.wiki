The onCourse CMS is now in its third iteration. After some years, we need to move onto the fourth version.


# Goals

## Simplify parts of the UI for beginner users

Some parts of the [existing UI](Existing-design) aren't as intuitive as they could be. What we have isn't bad, but our major problems are:

* speed: because we have to switch off all caching, the whole UI feels slow. Client-side generated CMS templates will help because we can split the web app (displaying content) from the CMS app (displaying the UI for editing content).
* maintenance: we have to deploy and maintain the web and cms apps together right now
* usability: our use of lightbox is confusing users, and in general we are being compared to Joomla/Wordpress/Drupal and we aren't as friendly for people with no web skills
* expansion: we want to make it easier to add new features


## Technical improvements

The CMS css files sometimes collide with the website itself, and so some sites have slightly broken CMS elements. We need to rebuild the stylesheets in a way that properly resets all styles for CMS elements and keeps them in a separate namespace.

In addition, the way we currently inject html into the page is a bit clumsy. Better that we simply inject a single js file into the header when logged in, and then drive the whole html templating on the browser. This eliminates Tapestry from this application, but also drives the actual website content from the web app rather than from the CMS app.

Removing Tapestry will also remove prototype.js and jquery-ui.js.

## Stronger API support

So far we've wrapped webDAV around most of the CMS, but moving to a fully client-side templating engine would force us to write a comprehensive REST api for every feature in the CMS. This would then open up more tooling for customers to create automation around. Perhaps updating pages automatically in response to campaigns or tying the CMS into a blog tool.

## Faster UI

A modern client-side js templating engine to create a more dynamic and faster UI.

## Predefined blocks

Ability for us to predefine some blocks like Mailchimp subscription and let users drop them in. This could also be implemented as a 'snippet' text insert tool as part of our ckeditor-style implementation.

## Image upload

Would need to integrate with our repository.

## New minor features

* Assign different templates to different built-in pages (/courses, /sites, etc)
* SEO page options (keywords, description, canonical links)
* Edit blocks directly from the page, with clarity that you are editing that block wherever it is used
* Edit-in-place rather than lightbox
* Introduce rich text editor like [CKEditor](http://ckeditor.com/demo#inline)
* The big sliding effect isn't terribly clear sometimes


# Technical choices

## Client

Right now we are considering Angular2, Ember and React. Other client-side libraries are possible, but we've excluded ExtJS for licensing and support reasons. The main choices have huge following and will likely survive for a while.


## Server

Server-side we'll be keeping most of our stack to serve RESTful GET/POST. CXF has a REST library which may be useful.
