On this page I would like to add some tips for writing better code - If you have other remarks or ideas, please just update the page.

- We need to start seperate the javascript code from the HTML and divide in different logical chunks (JS files) like game.js, menu.js ... (pull request #332 has loads of info on this, the menu section is a prime example on how to do it)
- Use the new pop ups created in the menu section
- Use standard HTML checks on input field (input type=number, type=password ...) instead of javascript (see pull request #359 for tips on this by Nico)
- Use stored procedures (check out pull request #359 for a lot of info on stored procedures by Nico) 
- The database tables themselves can be documented in mysql as well using techniques explained in pull request #381 - We should do this
- JavaScript tips by Nico #449 

DAO - MODEL - Tips by Nico

> Some times I think it is hard to know where I should place the code. Should I create a new DAO or does it fit snuggly together in an existing DAO? What string operations should I do in Model or should I do everything in DAO so that mostly nothing is needed to be done in Model? Maybe it doesn't matter and I am overthinking it? What string operations is "ok" to do in the smarty templates?

Ideally the model should not have much logic. It's just there to contain the data. If there's the need to _display_ the data in a specific way it's the responsibility of the template. For example you would store a raw date in the model, and just format it in the template with Smarty if you wanted to display it like YYYY-MM-DD.

The model is supposed to be re-usable across contexts. Think for example of an API, if we were to build a JSON or XML API we should be able to re-us the DAO/Model classes as-is, and just output JSON instead of using Smarty. If the model was already pre-formatted it means the API would output the data that has been pre-formatted for an HTML output.

Sometime it's useful to do minimal data transformation in the model, but I tend to always put these in separate functions. For example for on `Article`, there's a `getInto()` that returns the raw value from the DB as-is, but also a `getIntroHTML()` that returns it in a suitable way for HTML display (with smilies removed, ALCode inserted, etc.). If we ever built an API we would use `getIntro()` to populate the JSON.

Regarding the DAO, ideally each DAO should only apply to a single model entity.

In the templates, we should do whatever is needed for _display_ purposes: Formatting a date, HTML encoding a string, etc. If we were to do this in the model instead, it would prevent our ability to produce an API, or even re-use a specific model into 2 templates that do something completely different.

Consider an `Article` that has a `date` field. Let's say we format the date inside the model to YYYY-MM-DD because that's what's displayed on the site:

```php
class Article {
  ...
  public function __construct($id, ..., $date) {
    ...
    $this->date = date("YYYY-MM-DD", $date);
    ..
  }
```

Then in the template:
```
Written on: {$article->getDate()}
```

It's fine, but then now we want to generate an RSS feed for the articlee, and it turns out that in an RSS feed the date format is something like "Sat, 07 Sep 2002 0:00:01 GMT". Now we're stuck, because we don't have access to the raw date anymore, only the YYYY-MM-DD string version.

It's much better to store the raw date as we had it from the DB in the model, and then format only when we need it, in the template:

```
Written on: {$article->getDate() | date_format:"%Y-%M-%d"}
```

And in our RSS template:
```
<date>{$article->getDate() | date_format:"..."}</date>
```

Usually data transformation happens at the _boundary_ of a system. Either when the data goes in (transforming input submitted by the user) or when it goes out (For display). Internally the data should be as "raw" as possible.

Hope this helps, sorry for the long comment :wink: 