# NewspaperList

Trove.NewspaperList is simply a container class for [[Trove.NewspaperTitle|NewspaperTitle]] objects.

If initialised with a 'state' a query will be made to the Trove server to pre-populate the list.

    var my_newspaper_list = new Trove.NewspaperList({
        state: Trove.STATES.ACT,
        done: function(nlist) {
            for (var index in nlist.newspapers) {
                console.log(nlist.newspapers[index].title);
            }
        }
    });

If you want Newspapers for all states, there is a Trove.STATES.ALL enumeration (which is not the same as Trove.STATES.NATIONAL, which gets national newspaper titles).

If no state is specified on construction, use the get() method to retrieve the data from Trove.

    function my_done_callback(the_list) {
    };

    function my_fail_callback(the_list) {
    };

    var my_newspaper_list = new Trove.NewspaperList({
        done: my_done_callback,
        fail: my_fail_callback
    });
    my_newspaper_list.get({state: Trove.STATES.VIC});

The _done_ and _fail_ callbacks can be specified either in the constructor options, or the get() options.

The list of [[NewspaperTitles|NewspaperTitle]] will be stored in the newspapers attribute.
