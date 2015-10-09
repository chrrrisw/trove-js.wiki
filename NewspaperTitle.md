# Trove.NewspaperTitle

This class holds information about each newspaper title available in digital form on the Trove website.

    var my_title = new Trove.NewspaperTitle({
        done: function(the_title) {
            console.log(the_title.title, the_title.state);
        }
    });
    my_title.get({id: 166});

If the constructor is passed an init parameter, the request will be made immediately:

    var my_title = new Trove.NewspaperTitle({
        init: 166,
        done: function(the_title) {
            console.log(the_title.title, the_title.state);
        }
    });

The _done_ and _fail_ callbacks can be specified in both the constructor options and the get() options.

To get additional information on a title, specify an includes list (currently only supports Trove.INCLUDES.YEARS) and a data range (only valid if YEARS is included):

    my_title.get({
        id: 166,
        includes: [Trove.INCLUDES.YEARS]
    });

or:

    my_title.get({
        id: 166,
        includes: [Trove.INCLUDES.YEARS],
        range: '19250101-19251231'
    });

