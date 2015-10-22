# Trove.Contributor

Trove.Contributor is a class used to hold metadata on a contributor.

It can be constructed with an _init_ argument to request the data immediately:

```javascript
    var my_contributor = new Trove.Contributor({
        init: XXXX,
        done: function(contributor) {
            console.log(JSON.stringify(contributor, null, '\t'));
        }
    });
```

or you can use the _get()_ method to request the data at some later time:

```javascript
    var my_contributor = new Trove.Contributor({
        done: function(contributor) {
            console.log(JSON.stringify(contributor, null, '\t'));
        }
    });

    my_contributor.get({id: XXXX});
```

If you want to re-request data, perhaps with more included information, just call _get()_ again with the _includes_ and/or _reclevel_ options (the _id_ parameter is optional if specified earlier):

```javascript
    my_contributor.get({
        id: XXXX,
        reclevel: Trove.RECLEVEL.FULL
    });
```

You can also specify these on construction:

```javascript

    function contributor_done (contributor) {
        console.log(JSON.stringify(contributor, null, '\t'));
    }

    var my_contributor = new Trove.Contributor({
        init: XXXX,
        reclevel: Trove.RECLEVEL.FULL,
        includes: [Trove.INCLUDE.TAGS, Trove.INCLUDE.COMMENTS],
        done: contributor_done
    });
```

The _done_ and _fail_ callbacks can be set via the options on construction or on the _get()_ method. If set with the _get()_ method after being set on construction, the new callbacks will be used from there on.
