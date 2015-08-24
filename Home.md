The onCourse CMS is now in its third iteration. After some years, we need to move onto the fourth version.


# Goals

## Simplify parts of the UI for beginner users

Some parts of the UI aren't as intuitive as they could be. What we have isn't bad, but it would be nice to be able to:

* Edit blocks directly from the page, with clarity that you are editing that block wherever it is used
* Edit-in-place rather than lightbox
* Introduce rich text editor like [CKEditor](http://ckeditor.com/demo#inline)
* The big sliding effect isn't terribly clear sometimes


## Technical improvements

The CMS css files sometimes collide with the website itself, and so some sites have slightly broken CMS elements. We need to rebuild the stylesheets in a way that properly resets all styles for CMS elements and keeps them in a separate namespace.

In addition, the way we currently inject html into the page is a bit clumsy. Better that we simply inject a single js file into the header when logged in, and then drive the whole html templating on the browser. This eliminates Tapestry from this application, but also drives the actual website content from the web app rather than from the CMS app.

Removing Tapestry will also remove prototype.js and jquery-ui.js.

## Stronger API support

So far we've wrapped webDAV around most of the CMS, but moving to a fully client-side templating engine would force us to write a comprehensive api for every feature in the CMS. This would then open up more tooling for customers to create automation around. Perhaps updating pages automatically in response to campaigns or tying the CMS into a blog tool.

## Faster UI

In addition to the simplifications above, we can use a modern client-side js templating engine to create a more dynamic and faster UI.


## New features

* Assign different templates to different built-in pages (/courses, /sites, etc)


# Technical choices

## Client

Right now we are considering Angular2 and React. Other client-side libraries are possible, but we've excluded ExtJS for licensing and support reasons. The two main choices have huge following and will likely survive for a while.


## Server

Server-side we'll be keeping most of our stack to serve RESTful GET/POST. CXF has a REST library which may be useful.



# Other nice CMS engines

Some nice features after exploring the Wix website editor...

    nice introductory/orientation video for first time users of Wix website editor.
    briefly shows you where everything is and what you can do to start editing.

    you are in "editor" mode with a button in the top toolbar to "preview" the page.
    all other main buttons also located in the top toolbar (static), "save" "publish", nice UI.

    Multiple pop-up windows are really helpful where you click on a block or section on a page to edit, without having to go to a "settings" page, then click a particular page or block to edit.

    Other small useful items such as undo/redo buttons, buttons to switch between desktop and mobile view of the website you are editing.

    5 small icons that are static on every page along the left side that can expand with more options and tools: pages, design, add, apps, settings.

PAGES

    click and drag order of pages
    name and URL of page
    privacy
    SEO settings
    duplicate page
    page transitions

DESIGN

    pick a background template or upload your own
    pick a colour theme template or customise
    pick a font theme or customise

ADD

    text, images, choose from already uploaded images, music or videos, shapes/lines, buttons, social media apps

APPS

    Implement 3rd party apps such as a Mailchimp subscriber block

SETTINGS

    more tools and options to edit your website address, SEO, social media settings, Google Analytics

