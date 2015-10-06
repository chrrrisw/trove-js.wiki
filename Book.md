# Trove.Book

## Example

    var nl = new Trove.Book({
        init: 24834153,
        reclevel: Trove.RECLEVEL.FULL,
        includes: [Trove.INCLUDE.TAGS, Trove.INCLUDE.COMMENTS],
        done: function(b) {
            console.log(JSON.stringify(b, null, '\t'));
        }
    });
