# Trove.NewspaperArticle

## Example

    var nl = new Trove.NewspaperArticle({
        init: 73194857,
        reclevel: Trove.RECLEVEL.FULL,
        includes: [Trove.INCLUDE.TAGS, Trove.INCLUDE.COMMENTS],
        done: function(n) {
            console.log(JSON.stringify(n, null, '\t'));
        }
    });
