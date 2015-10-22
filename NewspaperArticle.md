# Trove.NewspaperArticle

Trove.NewspaperArticle is a class used to hold digitised newspaper articles.

It can be constructed with an _init_ argument to request the data immediately:

```javascript
    var my_article = new Trove.NewspaperArticle({
        init: 73194857,
        done: function(article) {
            console.log(JSON.stringify(article, null, '\t'));
        }
    });
```

or you can use the _get()_ method to request the data at some later time:

```javascript
    var my_article = new Trove.NewspaperArticle({
        done: function(article) {
            console.log(JSON.stringify(article, null, '\t'));
        }
    });

    my_article.get({id: 73194857});
```

If you want to re-request data, perhaps with more included information, just call _get()_ again with the _includes_ and/or _reclevel_ options (the _id_ parameter is optional if specified earlier):

```javascript
    my_article.get({
        id: 73194857,
        reclevel: Trove.RECLEVEL.FULL
    });
```

You can also specify these on construction:

```javascript

    function acticle_done (article) {
        console.log(JSON.stringify(article, null, '\t'));
    }

    var my_article = new Trove.NewspaperArticle({
        init: 73194857,
        reclevel: Trove.RECLEVEL.FULL,
        includes: [Trove.INCLUDE.TAGS, Trove.INCLUDE.COMMENTS],
        done: article_done
    });
```

The _done_ and _fail_ callbacks can be set via the options on construction or on the _get()_ method. If set with the _get()_ method after being set on construction, the new callbacks will be used from there on.
