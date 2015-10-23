# Trove.ContributorList

Trove.ContributorList is simply a container class for [[Trove.Contributor|Contributor]] objects. It will fetch the full list of Trove contributors from the NLA servers, or those matching the given _terms_.

_NOTE: It seems that, at this time, the Trove servers have a bug that returns an error if a search is attempted. Therefore, only the full list is available and you'll have to search it yourself._

get: reclevel, terms, done, fail,
## Example

```javascript
    function contributor_list_done (returned) {

        console.log('number of contributors', returned.contributors.length);

        for (var c in returned.contributors) {
            console.log(JSON.stringify(returned.contributors[c], null, '\t'));
        }

        returned.contributors[0].get({
            reclevel: Trove.RECLEVEL.FULL,
            done: function(returned2) {
                console.log(JSON.stringify(returned2, null, '\t'));
            }
        });

    }

    var my_contributor_list = new Trove.ContributorList({
        done: contributor_list_done
    });

    my_contributor_list.get();
```
