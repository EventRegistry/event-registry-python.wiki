Sometimes it might be valuable to know how often a particular concept or category is mentioned in the news on individual dates. How often was, for example, Barack Obama mentioned in the news over the last months?

To obtain this type of information we can use the `GetCounts()` class. For computing the popularity of Barack Obama in the news, we can use the following code:

```python
from eventregistry import *
er = EventRegistry(apiKey = YOUR_API_KEY)
q = GetCounts(er.getConceptUri("Obama"))
ret = er.execQuery(q)
```

The returned result would be something like:

```javascript
{
    "http://en.wikipedia.org/wiki/Barack_Obama": [
        {
            "count": 1123,
            "date": "2015-03-01"
        },
        {
            "count": 1695,
            "date": "2015-03-02"
        },
        // remaining values
    ]
}
```

The parameters that are accepted by the `GetCounts()` class are:
* `uriOrUriList`: a concept/category URI or a list of URIs for which to return the mention counts
* `type`: what do the provided URIs represent - `concept` (default) or `category`
* `returnInfo`: specify the details of the concepts/categories to return

You can request the counts for multiple items at once by providing a list of URIs:

```python
q = GetCounts([er.getConceptUri("Obama"), er.getConceptUri("Ebola")])
ret = er.execQuery(q)
```

There is also a related class `GetCountsEx()` with the same parameters, which returns the results in a format that is friendlier when a larger set of URIs is provided at once - the info about the concepts/categories is returned once in a separate list, and the daily counts reference them by index.
