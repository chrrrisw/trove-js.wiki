# Trove.Search

## Example

    var search = new Trove.Search();

    search.query({
        terms: 'periwinkle',
        zones: [Trove.ZONE.BOOK],
        number: 4,
        reclevel: Trove.RECLEVEL.FULL,
        done: function(s) {
            var skeys = Object.keys(s.items);
            var items;
            for (var index in skeys) {
                items = s.items[skeys[index]];
                for (var item_index in items) {
                    console.log(JSON.stringify(items[item_index], null, '\t'));
                }
            }
        },
        fail: function(s) {
            console.error('Failed');
        }
    });
