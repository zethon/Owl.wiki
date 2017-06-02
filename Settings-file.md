## Introduction

This is a brief explanation of the `settings.json` file and the settings it contains.

## Location 

`settings.json` is located in the user data directory. On Windows this is typically something like `c:\Users\Addy\Owl\Roaming\settings.json`. 

## Settings

#### `boardlist.background.color`

The background color of the board panel. This is `#444444` by default.

<hr/>

#### `navigation.thread.newposts`

When the user clicks on a thread that contains new posts, this setting will define where Owl scrolls when the thread is loaded. The possible three settings are:

* `new` - the first unread post
* `first` - the first post in the thread
* `last` - the last post in the thread

The default value is `new`.

<hr/>

#### `navigation.thread.nonewposts`

This defines where Owl scrolls when there are no unread posts in the thread. The two valid values are:

* `first` - the first post in the thread
* `last` - the last post in the thread

The default value is `last`.
<hr/>
