In order to search for events in Event Registry, we provide two classes - `QueryEvents` and `QueryEventsIter`. Both classes can be used to find events using a set of various types of search conditions.

The class `QueryEventsIter` is meant to obtain an iterator, that makes it easy to iterate over all events that match the search conditions. Alternatively, the `QueryEvents` class can be used to obtain a broader range of information about the matching events in various forms. In case of `QueryEvents`, the returned results can also be a timeline distribution of the matching events over time, distribution of matching events into predefined categories, list of top concepts in the matching events, etc.

The returned information about events follows the [Event data model](Data-models#event-data-model).

## QueryEventsIter

**Example of usage**

Before describing the class, here is a simple full example that prints the list of all events related to Barack Obama, from the latest to the oldest:

```python
from eventregistry import *
er = EventRegistry(apiKey = YOUR_API_KEY)
q = QueryEventsIter(conceptUri = er.getConceptUri("Obama"))
for event in q.execQuery(er, sortBy = "date"):
    print(event)
```

**Constructor**

`QueryEventsIter` is a derived class from `QueryEvents`. It's constructor can accept the following arguments:

```python
QueryEventsIter(keywords = None,
    conceptUri = None,
    categoryUri = None,
    sourceUri = None,
    sourceLocationUri = None,
    sourceGroupUri = None,
    authorUri = None,
    locationUri = None,
    lang = None,
    dateStart = None,
    dateEnd = None,
    reportingDateStart = None,
    reportingDateEnd = None,
    minSentiment = -1,
    maxSentiment = 1,
    minArticlesInEvent = None,
    maxArticlesInEvent = None,
    dateMentionStart = None,
    dateMentionEnd = None,
    keywordsLoc = "body",
    keywordSearchMode = "phrase",
    ignoreKeywords = None,
    ignoreConceptUri = None,
    ignoreCategoryUri = None,
    ignoreSourceUri = None,
    ignoreSourceLocationUri = None,
    ignoreSourceGroupUri = None,
    ignoreAuthorUri = None,
    ignoreLocationUri = None,
    ignoreLang = None,
    ignoreKeywordsLoc = "body",
    ignoreKeywordSearchMode = "phrase",
    requestedResult = None)
```

The parameters for which you don't specify a value will be ignored. In order for the query to be valid (=it can be executed by Event Registry), it has to have at least one positive condition (conditions that start with `ignore*` do not count as positive conditions). The meaning of the arguments is as follows:

* `keywords`: find events where articles mention the specified keywords. A single keyword/phrase can be provided as a string, multiple keywords/phrases can be provided as a list of strings. Use `QueryItems.AND()` if *all* provided keywords/phrases should be mentioned, or `QueryItems.OR()` if *any* of the keywords/phrases should be mentioned.
* `conceptUri`: find events where the concept with the specified concept URI is important. A single concept URI can be provided as a string, multiple concept URIs can be provided as a list of strings. Use `QueryItems.AND()` if *all* provided concepts should be mentioned, or `QueryItems.OR()` if *any* of the concepts should be mentioned. To obtain a concept URI based on a (partial) concept label use `EventRegistry.getConceptUri()`.
* `categoryUri`: find events that are assigned into a particular category. A single category URI can be provided as a string, multiple category URIs can be provided as a list of strings. Use `QueryItems.AND()` if *all* provided categories should be mentioned, or `QueryItems.OR()` if *any* of the categories should be mentioned. A category URI can be obtained based on a (partial) category name using `EventRegistry.getCategoryUri()`.
* `sourceUri`: find events that contain one or more articles that have been written by a news source `sourceUri`. If multiple sources should be considered, use `QueryItems.OR()` if *any* of the sources should report about the event, or `QueryItems.AND()` if *all* of them need to report about that event. Source URI for a given (partial) news source name can be obtained using `EventRegistry.getNewsSourceUri()`.
* `sourceLocationUri`: find events that were reported by news sources located in the given geographic location. If multiple source locations are provided, then put them into a list inside `QueryItems.OR()`. Location URI can either be a city or a country. Location URI for a given (partial) name can be obtained using `EventRegistry.getLocationUri()`.
* `sourceGroupUri`: find events that were reported by news sources that are assigned to the predefined source group(s). If multiple source groups are provided, then put them into a list inside `QueryItems.OR()`. Source group URI for a given name can be obtained using `EventRegistry.getSourceGroupUri()`.
* `authorUri`: find events that contain authors, which were written by a specific author. If multiple sources should be considered, use `QueryItems.OR()` if *any* of the authors should report about the event, or `QueryItems.AND()` if *all* of them need to report about that event. To obtain the author URI based on a (partial) author name and potential source domain name use `EventRegistry.getAuthorUri()`.
* `locationUri`: find events that occurred at a particular location. Location URI can either be a city or a country. If multiple locations are provided, resulting events have to match *any* of the locations. Location URI for a given name can be obtained using `EventRegistry.getLocationUri()`.
* `lang`: find events for which we found articles in the specified language. If more than one language is specified, resulting events have to be reported in *any* of the languages. See [supported languages](Supported-languages) for the list of language codes to use.
* `dateStart`: find events that occurred on or after `dateStart`. The date should be provided in YYYY-MM-DD format, `datetime.date` or `datetime.datetime`.
* `dateEnd`: find events that occurred before or on `dateEnd`. The date should be provided in YYYY-MM-DD format, `datetime.date` or `datetime.datetime`. Dates are in UTC: a `datetime` with a timezone is converted to UTC, one without a timezone is considered to be in UTC.
* `reportingDateStart`: find events where the average date of the articles about the event is on or after this date.
* `reportingDateEnd`: find events where the average date of the articles about the event is on or before this date.
* `minSentiment`: what should be the minimum sentiment value of an event? The range is from -1 (very negative) to 1 (very positive). NOTE: By setting a non-default value, events without a computed sentiment (events not reported in English) will be removed from the results.
* `maxSentiment`: what should be the maximum sentiment value of an event? The range is from -1 (very negative) to 1 (very positive). NOTE: By setting a non-default value, events without a computed sentiment (events not reported in English) will be removed from the results.
* `minArticlesInEvent`: find events that have been reported in at least `minArticlesInEvent` articles (regardless of language).
* `maxArticlesInEvent`: find events that have not been reported in more than `maxArticlesInEvent` articles (regardless of language).
* `dateMentionStart`: find events where articles explicitly mention a date that is equal or greater than `dateMentionStart`.
* `dateMentionEnd`: find events where articles explicitly mention a date that is lower or equal to `dateMentionEnd`.
* `ignoreKeywords`: ignore events where articles about the event mention the provided keywords. Specify the value as string or list in `QueryItems.OR()` or `QueryItems.AND()`.
* `ignoreConceptUri`: ignore events that are about all provided concepts. Specify the value as string or list in `QueryItems.OR()` or `QueryItems.AND()`.
* `ignoreCategoryUri`: ignore events that are about the provided set of categories. Specify the value as string or list in `QueryItems.OR()` or `QueryItems.AND()`.
* `ignoreSourceUri`: ignore events that have articles which have been reported by the specified list of news sources. Specify the value as string or list in `QueryItems.OR()`.
* `ignoreSourceLocationUri`: ignore events that have articles which have been reported by news sources located at the specified geographic location(s). Specify the value as string or list in `QueryItems.OR()`.
* `ignoreSourceGroupUri`: ignore events that have articles which have been reported by the news sources assigned to the specified source groups. Specify the value as string or list in `QueryItems.OR()`.
* `ignoreAuthorUri`: ignore events that contain articles that were reported by the specified author(s). Specify the value as string or list in `QueryItems.OR()`.
* `ignoreLang`: ignore events that are reported in any of the provided languages. Specify the value as string or list in `QueryItems.OR()`. See [supported languages](Supported-languages) for the list of language codes to use.
* `ignoreLocationUri`: ignore events that occurred in any of the provided locations. A location can be a city or a place. Specify value as string or list in `QueryItems.OR()`.
* `keywordsLoc`: where should we look when searching using the keywords provided by `keywords` parameter. "body" (default), "title", or "body,title"
* `keywordSearchMode`: how should the keywords be interpreted when searching. Possible values are "phrase" (default), "exact" and "simple". See the [keyword searches](Keyword-searches) page for details.
* `ignoreKeywordsLoc`: where should we look when searching using the keywords provided by the `ignoreKeywords` parameter. "body" (default), "title", or "body,title"
* `ignoreKeywordSearchMode`: the search mode to use for the keywords provided by the `ignoreKeywords` parameter. Possible values are "phrase" (default), "exact" and "simple".
* `requestedResult`: the information that should be returned as the result of the query. If `None` then by default we set `RequestEventsInfo()`.

When two or more parameters are specified in the constructor, the results will be computed in a way so that all conditions will be met. For example, if you specify `QueryEventsIter(keywords = "Barack Obama", conceptUri = "http://en.wikipedia.org/wiki/White_House")` then the resulting events will contain articles that mention phrase `Barack Obama` **and** have `White House` as an important concept.

**Creating `QueryEventsIter` using static methods**

The `QueryEventsIter` class can also be initialized in the following way:

`QueryEventsIter.initWithComplexQuery()` is a static method that can be used to create a complex query based on the [advanced query language](#advanced-query-language). You can call the method by providing an instance of `ComplexEventQuery` class. Alternatively, you can also call the method with a python dictionary or a string containing the JSON object matching the language (see the [examples](https://github.com/EventRegistry/event-registry-python/blob/master/eventregistry/examples/QueryEventsExamples.py)).

**Methods**

The class `QueryEventsIter` has two main methods: `count()` and `execQuery()`.

`count(er)` simply returns the number of events that match the specified conditions. `er` is the instance of the `EventRegistry` class. The call is a regular search, so it uses tokens like any other search.

`execQuery` method has the following format:

```python
execQuery(er,
    sortBy = "rel",
    sortByAsc = False,
    returnInfo = ReturnInfo(),
    maxItems = -1)
```

The method returns an iterator over the matching events. The events are downloaded as you iterate, 50 per request, so the number of requests (and used tokens) depends on how many events you read. Each call returns a new, independent iterator and the query object is not changed. The method accepts only the arguments listed here - a misspelled argument (e.g. `sortby`) raises a `TypeError`. If the server returns an error (for example because of an invalid URI in the query), a `QueryError` is raised while iterating or when calling `count()` - see [Errors and troubleshooting](Errors-and-troubleshooting).

* `er`: an instance of the `EventRegistry` class.
* `sortBy`: sets the order in which the resulting events are sorted, before returning. Options: `date` (by event date), `rel` (relevance to the query), `size` (number of articles).
* `sortByAsc`: should the results be sorted in ascending order.
* `returnInfo`: sets the properties of various types of data that is returned (events, concepts, categories, ...). See [details](ReturnInfo-class).
* `maxItems`: max number of events to return by the iterator. Use default (-1) to simply return all the events.

## QueryEvents

**Example of usage**

Before describing the `QueryEvents()` class and the event details that can be requested, let's look at an example of how it can be used:

```python
from eventregistry import *
er = EventRegistry(apiKey = YOUR_API_KEY)
q = QueryEvents(
    conceptUri = er.getConceptUri("Obama"),     # get events related to Barack Obama
    sourceUri = er.getNewsSourceUri("bbc"))     # that have been reported also by BBC
# return top 5 locations and organizations mentioned the most in these events
q.setRequestedResult(RequestEventsConceptAggr(conceptCount = 5,
    returnInfo = ReturnInfo(conceptInfo = ConceptInfoFlags(type = ["org", "loc"]))))
# execute the query
res = er.execQuery(q)
```

**Constructor**

`QueryEvents` constructor accepts the same arguments as [`QueryEventsIter`](#queryeventsiter)

**Creating `QueryEvents` using static methods**

The `QueryEvents` class can also be initialized in two other ways:

`QueryEvents.initWithEventUriWgtList()` is a static method that can be used to specify the set of event URIs and their weights that you want to use as the result. In this case, no query conditions are used and this set is used as the resulting set. All the return information about the events will be based on this set of events. `QueryEvents.initWithEventUriList()` does the same for a list of event URIs without the weights.

`QueryEvents.initWithComplexQuery()` is another static method that can be used to create a complex query based on the [advanced query language](#advanced-query-language). You can call the method by providing an instance of `ComplexEventQuery` class. Alternatively, you can also call the method with a python dict or a string containing the JSON object matching the language (see the [examples](https://github.com/EventRegistry/event-registry-python/blob/master/eventregistry/examples/QueryEventsExamples.py)).

### Returned information

When executing the query, there will be a set of events that will match the specified criteria. What information about these events is to be returned however still needs to be determined. Do you want to get the list of matching events? Maybe just the timeline when they happened? Maybe information where they happened?

The information to be returned by the matching events is determined by calling the `setRequestedResult()` method. The `setRequestedResult()` accepts as an argument an instance that has a base class `RequestEvents`. A query returns one type of result at a time - to get several of them, set a different requested result and execute the query again. Below are the classes that can be specified in the `setRequestedResult()` calls. In the signatures below, `returnInfo = ReturnInfo()` describes the default behaviour - the actual default value of the parameter is `None`, which is interpreted as `ReturnInfo()`.

`er.execQuery(q)` returns the response of the server as it is. If the server could not compute the result, the response contains an `error` property instead of the results; call `er.execQuery(q, raiseOnError = True)` to get a `QueryError` exception in that case.

**RequestEventsInfo**

```python
RequestEventsInfo(page = 1,
    count = 50,
    sortBy = "rel", sortByAsc = False,
    returnInfo = ReturnInfo())
```

`RequestEventsInfo` class provides detailed information about the resulting events.
* `page`: determines the page of the results to return (starting from 1).
* `count`: determines the number of events to return. Max events that can be returned per call is 50.
* `sortBy`: sets the order in which the resulting events are first sorted, before returning. Options: `date` (by event date), `rel` (relevance to the query), `size` (number of articles).
* `sortByAsc`: should the results be sorted in ascending order.
* `returnInfo`: sets the properties of various types of data that is returned (events, concepts, categories, ...). See [details](ReturnInfo-class).


**RequestEventsUriWgtList**

```python
RequestEventsUriWgtList(page = 1,
    count = 50000,
    sortBy = "rel", sortByAsc = False)
```

`RequestEventsUriWgtList` returns a simple list of event URIs and their weights that match criteria. Useful if you wish to obtain the full list of event URIs in a single query.
* `page`: determines the page of the results to return (starting from 1).
* `count`: determines the number of events to return. Max events that can be returned per call is 100.000.
* `sortBy`: sets the order in which the resulting events are first sorted, before returning. Options: `date` (by event date), `rel` (relevance to the query), `size` (number of articles).
* `sortByAsc`: should the results be sorted in ascending order.


**RequestEventsTimeAggr**

```python
RequestEventsTimeAggr()
```

`RequestEventsTimeAggr` computes how the resulting events are distributed over time. The constructor does not accept any additional arguments.


**RequestEventsKeywordAggr**

```python
RequestEventsKeywordAggr(lang = None)
```

`RequestEventsKeywordAggr` returns the keywords that best summarize the content of the resulting events.
* `lang`: the language in which to compute the list of top keywords. If `None`, the keywords are computed on all articles.


**RequestEventsConceptAggr**

```python
RequestEventsConceptAggr(conceptCount = 20,
    eventsSampleSize = 100000,
    returnInfo = ReturnInfo())
```

`RequestEventsConceptAggr` returns the concepts that occur the most frequently in the resulting events.
* `conceptCount`: number of top concepts to return (at most 200).
* `eventsSampleSize`: on what sample of results should the aggregate be computed (at most 1.000.000).
* `returnInfo`: what details about the concepts should be included in the returned information. See [details](ReturnInfo-class).


**RequestEventsLocAggr**

```python
RequestEventsLocAggr(eventsSampleSize = 100000,
    returnInfo = ReturnInfo())
```

`RequestEventsLocAggr` returns the information about the geographic locations where the resulting events happened.
* `eventsSampleSize`: on what sample of results should the aggregate be computed (at most 100.000).
* `returnInfo`: sets the properties of various types of data that is returned (events, concepts, categories, ...). See [details](ReturnInfo-class).


**RequestEventsLocTimeAggr**

```python
RequestEventsLocTimeAggr(eventsSampleSize = 100000,
    returnInfo = ReturnInfo())
```

`RequestEventsLocTimeAggr` provides combined details about the location and time of the resulting events.
* `eventsSampleSize`: sample of events to use to compute the location aggregate (at most 100.000)
* `returnInfo`: what details (about locations) should be included in the returned information


**RequestEventsConceptGraph**

```python
RequestEventsConceptGraph(conceptCount = 50,
    linkCount = 150,
    eventsSampleSize = 50000,
    returnInfo = ReturnInfo())
```

`RequestEventsConceptGraph` returns a graph of concepts. Concepts are connected if they are frequently occurring in the same events.
* `conceptCount`: number of top concepts (nodes) to return (at most 1,000).
* `linkCount`: number of edges in the graph (at most 2,000).
* `eventsSampleSize`: on what sample of events should the graph be computed (at most 300.000).
* `returnInfo`: the details about the types of returned data to include. See [details](ReturnInfo-class).


**RequestEventsConceptMatrix**

```python
RequestEventsConceptMatrix(conceptCount = 25,
    measure = "pmi",
    eventsSampleSize = 100000,
    returnInfo = ReturnInfo())
```

`RequestEventsConceptMatrix` computes a matrix of concepts and their dependencies. For individual concept pairs, it returns how frequently they co-occur in the resulting events and how *surprising* this is, based on the frequency of individual concepts.
* `conceptCount`: the number of concepts on which to compute the matrix (at most 200).
* `measure`: the measure to be used for computing the "surprise factor". Options: `pmi` (pointwise mutual information), `pairTfIdf` (pair frequency * IDF of individual concepts), `chiSquare`.
* `eventsSampleSize`: on what sample of events should the aggregate be computed (at most 300.000).
* `returnInfo`: the details about the types of returned data to include. See [details](ReturnInfo-class).


**RequestEventsConceptTrends**

```python
RequestEventsConceptTrends(
    conceptUris = None,
    conceptCount = 10,
    returnInfo = ReturnInfo())
```

`RequestEventsConceptTrends` provides a list of most popular concepts in the results and how they daily trend over time.
* `conceptUris`: list of concept URIs for which to return trending information. If `None`, then top concepts will be automatically computed
* `conceptCount`: number of top concepts to return (at most 50).
* `returnInfo`: the details about the returned concepts to include. See [details](ReturnInfo-class).


**RequestEventsSourceAggr**

```python
RequestEventsSourceAggr(sourceCount = 30,
    eventsSampleSize = 50000,
    returnInfo = ReturnInfo())
```

`RequestEventsSourceAggr` provides a list of top news sources that have written the most articles in the resulting events.
* `sourceCount`: number of top news sources to return (at most 200).
* `eventsSampleSize`: on what sample of events should the aggregate be computed (at most 100.000).
* `returnInfo`: the details about the types of returned data to include. See [details](ReturnInfo-class).


**RequestEventsDateMentionAggr**

```python
RequestEventsDateMentionAggr(minDaysApart = 0,
    minDateMentionCount = 5,
    eventsSampleSize = 100000)
```

`RequestEventsDateMentionAggr` provides information about the dates that have been found mentioned in the resulting events.
* `minDaysApart`: ignore events that don't have a date that is more than this number of days apart from the tested event
* `minDateMentionCount`: report only dates that are mentioned at least this number of times
* `eventsSampleSize`: on what sample of results should the aggregate be computed (at most 300.000)


**RequestEventsCategoryAggr**

```python
RequestEventsCategoryAggr(returnInfo = ReturnInfo())
```

`RequestEventsCategoryAggr` returns information about what categories are the resulting events about.
* `returnInfo`: the details about the returned categories to include. See [details](ReturnInfo-class).


**RequestEventsSentimentAggr**

```python
RequestEventsSentimentAggr()
```

`RequestEventsSentimentAggr` returns the distribution of the sentiment of the resulting events. The class does not accept any arguments. Added in version 11.0.


**RequestEventsAuthorAggr**

```python
RequestEventsAuthorAggr(authorCount = 50,
    includePeople = True,
    includeAgencies = True,
    eventsSampleSize = 50000,
    returnInfo = ReturnInfo())
```

`RequestEventsAuthorAggr` returns the authors that wrote the most articles about the resulting events. Added in version 11.0.
* `authorCount`: the number of top authors to return.
* `includePeople`: should the authors that are people be included.
* `includeAgencies`: should the authors that are news agencies be included.
* `eventsSampleSize`: on what sample of results should the aggregate be computed (at most 100.000).
* `returnInfo`: what details about the authors should be included in the returned information. See [details](ReturnInfo-class).


**RequestEventsBreakingEvents**

```python
RequestEventsBreakingEvents(page = 1,
    count = 50,
    minBreakingScore = 0.2,
    returnInfo = None)
```

`RequestEventsBreakingEvents` returns the list of events that are currently breaking.
* `page`: determines the page of the results to return (starting from 1).
* `count`: the number of events to return (at most 50).
* `minBreakingScore`: the minimum score of "breakingness" of the events to be returned.
* `returnInfo`: the details about the types of returned data to include. See [details](ReturnInfo-class).


**RequestEventsRecentActivity**

```python
RequestEventsRecentActivity(maxEventCount = 50,
    updatesAfterTm = None,
    updatesAfterMinsAgo = None,
    mandatoryLocation = True,
    minAvgCosSim = 0,
    returnInfo = None)
```

`RequestEventsRecentActivity` is to be used to get the events that match the particular set of search conditions and were identified/updated in Event Registry after the specified time.
* `maxEventCount`: maximum number of events to return (at most 2000). If more than 50 events are requested then the correspondingly higher number of tokens will be used with a single call.
* `updatesAfterTm`: starting time after which the resulting events should be identified/updated in Event Registry. Specify a datetime instance or a string in the format 'YYYY-MM-DDTHH:MM:SS.SSSS' that represents time in ISO format. The time is in UTC: a value with a timezone is converted to UTC, and a value without a timezone is considered to be in UTC. Set either `updatesAfterTm` or `updatesAfterMinsAgo`, but not both.
* `updatesAfterMinsAgo`: instead of specifying the `updatesAfterTm` you can also simply ask to get content that was identified/updated after some minutes ago. You can use this if you are calling the API in regular time intervals.
* `mandatoryLocation`: should we limit events to only those for which we were able to identify its geographical location?
* `minAvgCosSim`: what should be the minimum similarity of the articles in the returned events? A high value will only return events with articles with similar content. Valid values are between 0 and 1.
* `returnInfo`: the details about the types of returned data to include. See [details](ReturnInfo-class).



## Examples with multiple conditions

The examples below show how several constructor parameters can be combined into richer event queries. All provided conditions have to be satisfied at the same time (they are combined with a logical *and*).

**Larger protest events in France or Germany in 2024, not related to sports**

```python
from eventregistry import *
er = EventRegistry(apiKey = YOUR_API_KEY)

q = QueryEventsIter(
    conceptUri = er.getConceptUri("protest"),
    locationUri = QueryItems.OR([
        er.getLocationUri("France"),
        er.getLocationUri("Germany")
    ]),
    dateStart = "2024-01-01",
    dateEnd = "2024-12-31",
    # only events covered by at least 20 articles
    minArticlesInEvent = 20,
    ignoreCategoryUri = er.getCategoryUri("sports"))

for event in q.execQuery(er, sortBy = "size", maxItems = 50):
    print(event)
```

**Negative business events about a specific company, reported by top sources**

```python
q = QueryEvents(
    conceptUri = er.getConceptUri("Boeing"),
    categoryUri = er.getCategoryUri("business"),
    # only events with negative sentiment
    maxSentiment = -0.2,
    # the event has to be reported by at least one of these sources
    sourceUri = QueryItems.OR(["reuters.com", "bloomberg.com", "ft.com"]))
q.setRequestedResult(RequestEventsInfo(count = 50, sortBy = "date"))
res = er.execQuery(q)
```

**Where did events about a topic happen? Combine a keyword and concept condition and request the location aggregate**

```python
q = QueryEvents(
    keywords = QueryItems.OR(["flood", "flooding"]),
    conceptUri = er.getConceptUri("natural disaster"),
    lang = "eng")
q.setRequestedResult(RequestEventsLocAggr())
res = er.execQuery(q)
```

## Advanced query language

For many users, simply providing a list of concepts, keywords, sources etc. is not sufficient and a more complex way of specifying a query is required. For such purposes, we provide a query language where conditions can be specified in a particular JSON object, that resembles the query language used by the MongoDB. The grammar for the language is as follows:

```
ComplexEventQuery ::=
{
    "$query": CombinedQuery | BaseQuery,

    "$filter": {
        "minSentiment": null | float([-1,1]),
        "maxSentiment": null | float([-1,1])
    }
}

CombinedQuery ::=
{
    "$or": [ CombinedQuery | BaseQuery, ... ],
    "$not": null | CombinedQuery | BaseQuery
}

CombinedQuery ::=
{
    "$and": [ CombinedQuery | BaseQuery, ... ],
    "$not": null | CombinedQuery | BaseQuery
}

BaseQuery ::=
{
    "conceptUri": null | string | { "$or": [ string, ... ]} | { "$and": [ string, ... ]},
    "keyword": null | string | { "$or": [ string, ... ]} | { "$and": [ string, ... ]},
    "categoryUri": null | string | { "$or": [ string, ... ]} | { "$and": [ string, ... ]},
    "lang": null | string | { "$or": [ string, ... ]} | { "$and": [ string, ... ]},

    "sourceUri": null | string | { "$or": [ string, ... ]},
    "sourceLocationUri": null | string | { "$or": [ string, ... ]},
    "sourceGroupUri": null | string | { "$or": [ string, ... ]},

    "authorUri": null | string | { "$or": [ string, ... ]} | { "$and": [ string, ... ]},

    "locationUri": null | string | { "$or": [ string, ... ]},

    "dateStart": null | string,
    "dateEnd": null | string,
    "dateMention": null | [string, ...],

    "keywordLoc": null | "body" | "title" | "title,body",
    "keywordSearchMode": null | "simple" | "exact" | "phrase",

    "minArticlesInEvent": null | int,
    "maxArticlesInEvent": null | int,

    "$not": null | CombinedQuery | BaseQuery
}
```

### Explanation

Each complex event query needs to be a JSON object that has a `$query` key. The `$query` key must contain another JSON object that should be parsable as a `CombinedQuery` or a `BaseQuery`. A `CombinedQuery` can be used to specify a list of conditions, where all (`$and`) or any (`$or`) conditions should hold. The `CombinedQuery` can also contain a `$not` key containing another `CombinedQuery` or `BaseQuery` defining the results that should be excluded from the results computed by the `$and` or `$or` conditions.

The `BaseQuery` represents a JSON object with actual conditions to search for. These (positive) conditions can include concepts, keywords, categories, sources, authors, etc. to search for. If multiple conditions are specified, for example, a `conceptUri` as well as a `sourceUri`, then results will have to match all the conditions. The `BaseQuery` can also contain the `$not` key specifying results to exclude from the results matching the positive conditions of the `BaseQuery`. A `BaseQuery` containing only the `$not` key is not a valid query (since it has no positive conditions).

Using this language you can specify queries that are not possible to express using the constructor parameters in `QueryEvents` or `QueryEventsIter`.

### Examples

Here are some examples of queries and what they would return:

A query that would return the list of events that are about Twitter or have been covered by Techcrunch and Arstechnica.

```json
{
    "$query": {
        "$or": [
            { "conceptUri": "http://en.wikipedia.org/wiki/Twitter" },
            { "sourceUri": { "$and": ["techcrunch.com", "arstechnica.com"] } }
        ]
    }
}
```

A query that finds events that happened in London or Berlin and were not reported in Arabic or Spanish language:

```json
{
    "$query": {
        "locationUri": {
            "$or": [
                "http://en.wikipedia.org/wiki/London",
                "http://en.wikipedia.org/wiki/Berlin"
            ]
        },
        "$not": {
            "lang": {
                "$or": ["ara", "spa"]
            }
        }
    }
}
```

Depending on your preference, you can build such JSONs for these complex queries yourself or you can use the associated classes such as `ComplexEventQuery()`, `CombinedQuery()` and `BaseQuery()`. The `BaseQuery` constructor accepts the conditions as the parameters `keyword`, `conceptUri`, `categoryUri`, `sourceUri`, `locationUri`, `lang`, `dateStart`, `dateEnd`, `dateMention`, `sourceLocationUri`, `sourceGroupUri`, `authorUri`, `keywordLoc`, `keywordSearchMode`, `minMaxArticlesInEvent` (a tuple with the minimum and maximum number of articles in the event) and `exclude` (which becomes the `$not` part of the query). The `keywordSearchMode` parameter (`"phrase"` (default), `"exact"` or `"simple"`, see [keyword searches](Keyword-searches)) is available since version 11.0. Below is an example where we search for events that are either about Donald Trump or are in the Politics category, but did not occur in February 2017 or mention Barack Obama:

```python
from eventregistry import *
er = EventRegistry(apiKey = YOUR_API_KEY)
trumpUri = er.getConceptUri("Trump")
obamaUri = er.getConceptUri("Obama")
politicsUri = er.getCategoryUri("politics")
cq = ComplexEventQuery(
    CombinedQuery.OR(
        [
            BaseQuery(conceptUri = trumpUri),
            BaseQuery(categoryUri = politicsUri)
        ],
        exclude = CombinedQuery.OR([
            BaseQuery(dateStart = "2017-02-01", dateEnd = "2017-02-28"),
            BaseQuery(conceptUri = obamaUri)])
    ))
q = QueryEvents.initWithComplexQuery(cq)
q.setRequestedResult(RequestEventsInfo())
res = er.execQuery(q)
```

Here is a richer example with nested conditions. We search for events that are about acquisitions in either the technology or pharmaceutical sector (expressed as a combination of category and concept conditions), that happened in the United States, and we exclude events about lawsuits:

```python
er = EventRegistry(apiKey = YOUR_API_KEY)
cq = ComplexEventQuery(
    CombinedQuery.AND(
        [
            BaseQuery(conceptUri = er.getConceptUri("acquisition")),
            CombinedQuery.OR([
                BaseQuery(categoryUri = er.getCategoryUri("computers")),
                BaseQuery(conceptUri = er.getConceptUri("pharmaceutical industry"))
            ]),
            BaseQuery(locationUri = er.getLocationUri("United States"))
        ],
        exclude = BaseQuery(conceptUri = er.getConceptUri("lawsuit"))
    ))

iter = QueryEventsIter.initWithComplexQuery(cq)
for event in iter.execQuery(er, sortBy = "date", maxItems = 100):
    print(event)
```

If you've built the Python dictionary with the query yourself, you can also use like this:

```python
er = EventRegistry(apiKey = YOUR_API_KEY)
q = QueryEvents.initWithComplexQuery({ '$query': { ... } })
q.setRequestedResult(RequestEventsInfo())
res = er.execQuery(q)
```

In this case, you need to make sure you're providing a valid query in the JSON.

Similarly, if you would  like to use the `QueryEventsIter` to quickly iterate over the results, you can also use the `initWithComplexQuery` method like this:

```python
er = EventRegistry(apiKey = YOUR_API_KEY)
q = QueryEventsIter.initWithComplexQuery({ '$query': { ... } })
for event in q.execQuery(er):
    print(event)
```