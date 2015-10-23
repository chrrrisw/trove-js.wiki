# Trove.Map

Trove.Map is a class used to hold metadata on a map. It is a subclass of Trove.Work.

It can be constructed with an _init_ argument to request the data immediately:

```javascript
    var my_map = new Trove.Map({
        init: 189341370,
        done: function(map) {
            console.log(JSON.stringify(map, null, '\t'));
        }
    });
```

or you can use the _get()_ method to request the data at some later time:

```javascript
    var my_map = new Trove.Map({
        done: function(map) {
            console.log(JSON.stringify(map, null, '\t'));
        }
    });

    my_map.get({id: 189341370});
```

If you want to re-request data, perhaps with more included information, just call _get()_ again with the _includes_ and/or _reclevel_ options (the _id_ parameter is optional if specified earlier):

```javascript
    my_map.get({
        id: 189341370,
        reclevel: Trove.RECLEVEL.FULL
    });
```

You can also specify these on construction:

```javascript

    function map_done (map) {
        console.log(JSON.stringify(map, null, '\t'));
    }

    var my_map = new Trove.Map({
        init: 189341370,
        reclevel: Trove.RECLEVEL.FULL,
        includes: [Trove.INCLUDE.TAGS, Trove.INCLUDE.COMMENTS],
        done: map_done
    });
```

The _done_ and _fail_ callbacks can be set via the options on construction or on the _get()_ method. If set with the _get()_ method after being set on construction, the new callbacks will be used from there on.
