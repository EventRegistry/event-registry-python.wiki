When you want to find detailed information about a specific event you can use the `QueryEventArticlesIter` and `QueryEvent` classes. The classes can be used to obtain all the information that is in Event Registry shown on the event page (i.e. [https://eventregistry.org/event/eng-2940883](https://eventregistry.org/event/eng-2940883)).

## QueryEventArticlesIter

The `QueryEventArticlesIter` class is a helper class that allows one to quickly obtain the list of articles that are associated with a particular event.

**Example of usage**

A simple example that will list all English articles about event `eng-2940883` is as follows:

```python
from eventregistry import *
er = EventRegistry(apiKey = YOUR_API_KEY)
iter = QueryEventArticlesIter("eng-2940883", lang = "eng")
for art in iter.execQuery(er, sortBy = "date"):
    print(art)
```

`QueryEventArticlesIter` constructor accepts the following arguments:

```python
QueryEventArticlesIter(eventUri,
    lang = None,
    keywords = None,
    conceptUri = None,
    categoryUri = None,
    sourceUri = None,
    sourceLocationUri = None,
    sourceGroupUri = None,
    authorUri = None,
    locationUri = None,
    dateStart = None,
    dateEnd = None,
    dateMentionStart = None,
    dateMentionEnd = None,
    keywordsLoc = "body",
    keywordSearchMode = "phrase",

    startSourceRankPercentile = 0,
    endSourceRankPercentile = 100,
    minSentiment = -1,
    maxSentiment = 1)
```

* `eventUri`: the event URI from which we want to obtain news articles.
* `lang`: return articles that are written in the specified language.
    If more than one language is specified, resulting articles should be written in *any* of the languages.
* `keywords`: limit the event articles to those that mention the specified keywords.
    A single keyword/phrase can be provided as a string, multiple keywords/phrases can be provided as a list of strings.
    Use `QueryItems.AND()` if *all* provided keywords/phrases should be mentioned, or `QueryItems.OR()` if *any* of the keywords/phrases should be mentioned.
    or `QueryItems.OR()` to specify a list of keywords where any of the keywords have to appear
* `conceptUri`: limit the event articles to those where the concept with concept URI is mentioned.
    A single concept URI can be provided as a string, multiple concept URIs can be provided as a list of strings.
    Use `QueryItems.AND()` if *all* provided concepts should be mentioned, or `QueryItems.OR()` if *any* of the concepts should be mentioned.
    To obtain a concept URI using a concept label use `EventRegistry.getConceptUri()`.
* `categoryUri`: limit the event articles to those that are assigned into a particular category.
    A single category can be provided as a string, while multiple categories can be provided as a list in `QueryItems.AND()` or `QueryItems.OR()`.
    A category URI can be obtained from a category name using `EventRegistry.getCategoryUri()`.
* `sourceUri`: limit the event articles to those that were written by a news source sourceUri.
    If multiple sources should be considered, use `QueryItems.OR()` to provide a list of sources.
    Source URI for a given news source name can be obtained using `EventRegistry.getNewsSourceUri()`.
* `sourceLocationUri`: limit the event articles to those that were written by news sources located in the given geographic location.
    If multiple source locations are provided, then put them into a list inside `QueryItems.OR()`
    Location URI can either be a city or a country. Location URI for a given name can be obtained using `EventRegistry.getLocationUri()`.
* `sourceGroupUri`: limit the event articles to those that were written by news sources that are assigned to the specified source group.
    If multiple source groups are provided, then put them into a list inside `QueryItems.OR()`
    Source group URI for a given name can be obtained using `EventRegistry.getSourceGroupUri()`.
* `authorUri`: find articles that were written by a specific author.
    If multiple authors should be considered, use `QueryItems.OR()` to provide a list of authors.
    Author URI for a given author name can be obtained using `EventRegistry.getAuthorUri()`.
* `locationUri`: find articles that describe something that occurred at a particular location. The value can be a string or a list of strings provided in `QueryItems.OR()`.
    Location URI can either be a city or a country. Location URI for a given name can be obtained using `EventRegistry.getLocationUri()`.
* `dateStart`: find articles that were written on or after dateStart. The date should be provided in YYYY-MM-DD format, `datetime.date` or `datetime.datetime`.
* `dateEnd`: find articles that occurred before or on dateEnd. The date should be provided in YYYY-MM-DD format, `datetime.date` or `datetime.datetime`.
* `dateMentionStart`: limit the event articles to those that explicitly mention a date that is equal or greater than dateMentionStart.
* `dateMentionEnd`: limit the event articles to those that explicitly mention a date that is lower or equal to dateMentionEnd.
* `keywordsLoc`: where should we look when searching using the keywords provided by "keywords" parameter. "body" (default), "title", or "body,title"
* `keywordSearchMode`: how should the keywords be interpreted when searching. Possible values are "phrase" (default), "exact" and "simple". See the [keyword searches](Keyword-searches) page for details.
* `startSourceRankPercentile`: starting percentile of the sources to consider in the results (default: 0). The value should be in range 0-100 and divisible by 10.
* `endSourceRankPercentile`: ending percentile of the sources to consider in the results (default: 100). The value should be in range 0-100 and divisible by 10.
* `minSentiment` and `maxSentiment`: limit the event articles to those with the sentiment in the given range [-1, 1]. Setting a non-default value removes articles without a computed sentiment (non-English articles).

**Methods**

The class has two main methods: `count()` and `execQuery()`.

```python
count(er)
```

`count(er)` method simply returns the number of articles assigned to the event that match the conditions specified in the constructor. Expected arguments are:
* `er` is the instance of the `EventRegistry` class.


```python
execQuery(er,
    sortBy = "cosSim", sortByAsc = False,
    returnInfo = ReturnInfo(),
    maxItems = -1)
```
The `execQuery` returns an iterator over the articles in the event (the actual default value of `returnInfo` is `None`, which is interpreted as `ReturnInfo()`). To limit the results to a subset of the articles about the event, specify the conditions (keywords, sources, dates, ...) in the constructor of the class. The method accepts only the arguments listed here - a misspelled argument raises a `TypeError`. If the server returns an error (for example for an invalid event URI), a `QueryError` is raised while iterating or when calling `count()` - see [Errors and troubleshooting](Errors-and-troubleshooting). The parameters are:
* `er`: an instance of EventRegistry class that should be used to obtain the necessary data.
* `sortBy`: the order in which event articles are sorted. Options: `date` (published date), `cosSim` (closeness to event centroid), `sourceImportance` (importance of the news source).
* `sortByAsc`: should the results be sorted in ascending order (`True`) or descending (`False`).
* `returnInfo`: what details should be included in the returned information. See [details](ReturnInfo-class).
* `maxItems`: max number of articles about the event to return by the iterator. Use default (-1) to simply return all the articles.


## QueryEvent

The `QueryEvent class` provides a more extended set of functionalities for a given event. The class can be used to obtain not only the list of associated articles but also core event information, a timeline of reporting about the event, list of top news sources reporting about the event, related events, etc.


**Example of usage**

To start, let us look at a simple example of usage of the `QueryEvent()` class to obtain information about event with URI `eng-2940883`:

```python
from eventregistry import *
er = EventRegistry(apiKey = YOUR_API_KEY)
# we are interested in event with URI eng-2940883
q = QueryEvent("eng-2940883")
# get core event information (location, date, top concepts, ...)
q.setRequestedResult(RequestEventInfo())
res = er.execQuery(q)
```
The resulting JSON object contained in `res` will contain:

```javascript
{
    "eng-2940883": {
        "info": { ... },    // details about the event
    }
}
```

The returned information about the event follows the [Event data model](Data-models#event-data-model).


`QueryEvent` constructor accepts a single argument `eventUriOrList`:

```python
QueryEvent(eventUriOrList,
    requestedResult = None)
```

* `eventUriOrList`: can be a string representing a single event URI or it can be a list of event URIs (at most 50). For all requested results except `RequestEventInfo()`, only a single event URI can be provided.
* `requestedResult`: the information about the event to return. Can be any of the `RequestEvent*` classes described below. If `None`, then the `RequestEventInfo()` instance will be set.



### Returned information

`QueryEvent` class provides a method `setRequestedResult()` that can be used to specify which details about the event you wish to obtain. The argument in the method call has to be an instance that has a base class `RequestEvent`. Below are the classes that can be specified in the `setRequestedResult()` calls:


**RequestEventInfo**

```python
RequestEventInfo(returnInfo = ReturnInfo())
```

In this and the following signatures, `returnInfo = ReturnInfo()` describes the default behaviour - the actual default value of the parameter is `None`, which is interpreted as `ReturnInfo()`.

`RequestEventInfo` class can provide the core information about the event - the title, summary, location, date, concepts, categories and the number of articles reporting about the event.
* `returnInfo`: sets the properties of various types of data that is returned (event details, concepts, categories, news sources, ...)


**RequestEventArticles**

```python
RequestEventArticles(page = 1,
    count = 100,

    lang = None,
    keywords = None,
    conceptUri = None,
    categoryUri = None,
    sourceUri = None,
    sourceLocationUri = None,
    sourceGroupUri = None,
    authorUri = None,
    locationUri = None,
    dateStart = None,
    dateEnd = None,
    dateMentionStart = None,
    dateMentionEnd = None,
    keywordsLoc = "body",
    keywordSearchMode = "phrase",

    startSourceRankPercentile = 0,
    endSourceRankPercentile = 100,

    sortBy = "cosSim", sortByAsc = False,
    returnInfo = ReturnInfo())
```
`RequestEventArticles` returns details about the articles assigned to the event. The class accepts only the arguments listed here - a misspelled argument raises a `TypeError`. Most commonly, you only need to set the `page`, `count`, `sortBy` and `returnInfo` parameters, but the class also supports limiting results to a subset of articles by specifying parameters that are otherwise available when searching for articles in general. Full list of parameters is described below:
* `page`: which page of the articles to return (starting from 1).
* `count`: number of articles to return (max 100).

* `lang`: return articles that are written in the specified language.
    If more than one language is specified, resulting articles should be written in *any* of the languages.
* `keywords`: limit the event articles to those that mention the specified keywords.
    A single keyword/phrase can be provided as a string, multiple keywords/phrases can be provided as a list of strings.
    Use `QueryItems.AND()` if *all* provided keywords/phrases should be mentioned, or `QueryItems.OR()` if *any* of the keywords/phrases should be mentioned.
    or `QueryItems.OR()` to specify a list of keywords where any of the keywords have to appear
* `conceptUri`: limit the event articles to those where the concept with concept URI is mentioned.
    A single concept URI can be provided as a string, multiple concept URIs can be provided as a list of strings.
    Use `QueryItems.AND()` if *all* provided concepts should be mentioned, or `QueryItems.OR()` if *any* of the concepts should be mentioned.
    To obtain a concept URI using a concept label use `EventRegistry.getConceptUri()`.
* `categoryUri`: limit the event articles to those that are assigned into a particular category.
    A single category can be provided as a string, while multiple categories can be provided as a list in `QueryItems.AND()` or `QueryItems.OR()`.
    A category URI can be obtained from a category name using `EventRegistry.getCategoryUri()`.
* `sourceUri`: limit the event articles to those that were written by a news source sourceUri.
    If multiple sources should be considered, use `QueryItems.OR()` to provide a list of sources.
    Source URI for a given news source name can be obtained using `EventRegistry.getNewsSourceUri()`.
* `sourceLocationUri`: limit the event articles to those that were written by news sources located in the given geographic location.
    If multiple source locations are provided, then put them into a list inside `QueryItems.OR()`
    Location URI can either be a city or a country. Location URI for a given name can be obtained using `EventRegistry.getLocationUri()`.
* `sourceGroupUri`: limit the event articles to those that were written by news sources that are assigned to the specified source group.
    If multiple source groups are provided, then put them into a list inside `QueryItems.OR()`
    Source group URI for a given name can be obtained using `EventRegistry.getSourceGroupUri()`.
* `authorUri`: find articles that were written by a specific author.
    If multiple authors should be considered, use `QueryItems.OR()` to provide a list of authors.
    Author URI for a given author name can be obtained using `EventRegistry.getAuthorUri()`.
* `locationUri`: find articles that describe something that occurred at a particular location. The value can be a string or a list of strings provided in `QueryItems.OR()`.
    Location URI can either be a city or a country. Location URI for a given name can be obtained using `EventRegistry.getLocationUri()`.
* `dateStart`: find articles that were written on or after dateStart. The date should be provided in YYYY-MM-DD format, `datetime.date` or `datetime.datetime`.
* `dateEnd`: find articles that occurred before or on dateEnd. The date should be provided in YYYY-MM-DD format, `datetime.date` or `datetime.datetime`.
* `dateMentionStart`: limit the event articles to those that explicitly mention a date that is equal or greater than dateMentionStart.
* `dateMentionEnd`: limit the event articles to those that explicitly mention a date that is lower or equal to dateMentionEnd.
* `keywordsLoc`: where should we look when searching using the keywords provided by "keywords" parameter. "body" (default), "title", or "body,title"
* `keywordSearchMode`: how should the keywords be interpreted when searching. Possible values are "phrase" (default), "exact" and "simple". See the [keyword searches](Keyword-searches) page for details.
* `startSourceRankPercentile`: starting percentile of the sources to consider in the results (default: 0). The value should be in range 0-100 and divisible by 10.
* `endSourceRankPercentile`: ending percentile of the sources to consider in the results (default: 100). The value should be in range 0-100 and divisible by 10.

* `sortBy`: how should the articles be sorted before we decide which ones to return. Options: `date` (published date), `cosSim` (closeness to event centroid).
* `sortByAsc`: should the results be sorted in ascending order (`True`) or descending (`False`).
* `returnInfo`: sets the properties of various types of data that is returned (articles, concepts, categories, news sources, ...)


**RequestEventArticleUriWgts**

```python
RequestEventArticleUriWgts(lang = None,
    sortBy = "cosSim", sortByAsc = False)
```
`RequestEventArticleUriWgts` returns a simple list of article URIs for articles that are assigned to the event.
* `lang`: languages in which should the returned articles be. If `None` is used, then articles in the event will not be filtered by language.
* `sortBy` and `sortByAsc` parameters determine in which order should the URIs be returned.


**RequestEventKeywordAggr**

```python
RequestEventKeywordAggr(lang = None)
```
`RequestEventKeywordAggr` returns top keywords extracted from articles in the event
* `lang`: if not `None` then the top keywords will only be computed from the articles in the specified language.


**RequestEventSourceAggr**

```python
RequestEventSourceAggr()
```

`RequestEventSourceAggr` returns the information about the news sources that reported about the event. The class does not accept any additional arguments.


**RequestEventDateMentionAggr**

```python
RequestEventDateMentionAggr()
```

`RequestEventDateMentionAggr` returns information about the dates that were mentioned in the articles about the event. The class does not accept any additional arguments.


**RequestEventArticleTrend**

```python
RequestEventArticleTrend(lang = None,
    page = 1,
    count = 100,
    minArticleCosSim = -1,
    returnInfo = None)
```

`RequestEventArticleTrend` provides a list of core article information that can be used to display how the intensity of reporting about the event has been changing over time.
* `lang`: languages for which to compute the trends. If `None`, the trends are computed for all articles.
* `page`: page of the articles for which to return the information (starting from 1).
* `count`: number of articles returned per page (at most 100).
* `minArticleCosSim`: ignore articles that have the cosine similarity to the event centroid lower than the specified value (-1 for no limit).
* `returnInfo`: what details should be included in the returned information. If `None`, the articles are returned without the body.


**RequestEventSimilarEvents**

```python
RequestEventSimilarEvents(conceptInfoList,
    count = 50,
    dateStart = None,
    dateEnd = None,
    addArticleTrendInfo = False,
    aggrHours = 6,
    returnInfo = ReturnInfo()
)
```
`RequestEventSimilarEvents` returns a list of events related to the given event.
* `conceptInfoList`: array of concepts and their importance, e.g. [{ "uri": "http://en.wikipedia.org/wiki/Barack_Obama", "wgt": 100 }, ...].  The list of at most 20 concepts is used to identify the related events.
* `count` determines the number of similar events to return (max 50).
* `dateStart`: what can be the oldest date of the similar events.
* `dateEnd`: what can be the newest date of the similar events.
* `addArticleTrendInfo`: add info how the articles in the similar events are distributed over time.
* `aggrHours`: if `addArticleTrendInfo == True` then this is the aggregating time window.
* `returnInfo`: what details should be included in the returned information. See [details](ReturnInfo-class).