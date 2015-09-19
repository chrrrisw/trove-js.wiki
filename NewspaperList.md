# NewspaperList

Trove.NewspaperList is simply a container object for Trove.Newspaper objects.

If initialised with a 'state' a query will be made to the Trove server to pre-populate the list.

    var l = Trove.NewspaperList({state: 'act'});

If you want Newspapers for all states, initialise without a 'state' and then call 'get'.

    var l = Trove.NewspaperList().get();

The get() method also accepts a 'state':

    var l = Trove.NewspaperList().get({state: 'vic'});
