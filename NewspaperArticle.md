# Trove.NewspaperArticle

Trove.NewspaperArticle is a class used to hold digitised newspaper articles.

It can be constructed with an _init_ argument to request the data immediately:

    var my_article = new Trove.NewspaperArticle({
        init: 73194857,
        done: function(n) {
            console.log(JSON.stringify(n, null, '\t'));
        }
    });

or you can use the get() method to request the data at some later time:

    var my_article = new Trove.NewspaperArticle({
        done: function(n) {
            console.log(JSON.stringify(n, null, '\t'));
        }
    });
    my_article.get({id: 73194857});

If you want to re-request data, perhaps with more included information, just call get() again with the includes and reclevel options (the id parameter is optional if set earlier):

    my_article.get({
        id: 73194857,
        reclevel: Trove.RECLEVEL.FULL
    });

You can also specify these on construction:

    var my_article = new Trove.NewspaperArticle({
        init: 73194857,
        reclevel: Trove.RECLEVEL.FULL,
        includes: [Trove.INCLUDE.TAGS, Trove.INCLUDE.COMMENTS],
        done: function(n) {
            console.log(JSON.stringify(n, null, '\t'));
        }
    });

The _done_ and _fail_ callbacks can be set via the options on construction or on the get() method.

