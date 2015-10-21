# Trove.Article

Subclass of Trove.Work.

```javascript
    var my_article = new Trove.Article({
        init: 66672502,
        reclevel: Trove.RECLEVEL.FULL,
        includes: [Trove.INCLUDES.TAGS, Trove.INCLUDES.COMMENTS],
        done: function(returned) {
            console.log(JSON.stringify(returned, null, '\t'));
        }
    });
```

or

```javascript
    function article_done(article) {
        console.log(JSON.stringify(article, null, '\t'));
    }

    var my_article = new Trove.Article({
        init: 66672502,
        reclevel: Trove.RECLEVEL.FULL,
        includes: [Trove.INCLUDES.TAGS, Trove.INCLUDES.COMMENTS],
        done: article_done
    });
```