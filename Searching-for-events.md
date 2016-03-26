In order to search for events in Event Registry we provide the `QueryEvents` class. The events that will be computed as the result of the query have to match all specified conditions. 

Before describing the `QueryEvents()` class and the event details that can be requested, let's look at an example of how it can be used:

**Example**

```python
from eventregistry import *
er = EventRegistry()
q = QueryEvents()
# get events related to Barack Obama
q.addConcept(er.getConceptUri("Obama"))
# that have been reported also by BBC
q.addNewsSource(er.getNewsSourceUri("bbc"))
# return event details for largest 30 events
q.addRequestedResult(RequestEventsInfo(page = 1, count = 30, sortBy = "size", sortByAsc = False))   
# return top 5 locations and organizations mentioned the most in these events
q.addRequestedResult(RequestEventsConceptAggr(conceptCount = 5, 
    returnInfo = ReturnInfo(conceptInfo = ConceptInfoFlags(type = ["org", "loc"]))))        
# execute the query
res = er.execQuery(q)
```

The returned information about events follows the [Event data model](Data-models#event-data-model).

##QueryEvents

`QueryEvents` constructor accepts the following arguments:

```python
QueryEvents(keywords = "",
        conceptUri = [],
        sourceUri = [],
        locationUri = [],
        categoryUri = [],
        lang = [],
        dateStart = "",
        dateEnd = "",
        minArticlesInEvent = 0,
        maxArticlesInEvent = sys.maxint,
        dateMentionStart = "",
        dateMentionEnd = "",
        ignoreKeywords = "",
        ignoreConceptUri = [],
        ignoreLocationUri = [],
        ignoreSourceUri = [],
        ignoreCategoryUri = [],
        ignoreLang = [],
        categoryIncludeSub = True,
        ignoreCategoryIncludeSub = True)
```

If a parameter value equals to the default value then it is ignored. In order for the query to be valid (=it can be executed by Event Registry), it has to have at least one positive condition (conditions that start with `ignore*` do not count as positive conditions). The meaning of the arguments is the following

* `keywords`: find events where articles mention all the specified keywords. In case of multiple keywords, separate them with space. Example: "apple iphone".
* `conceptUri`: find events where the concept with concept uri is important. A single concept uri can be provided as a string, multiple concept uris can be provided as a list of strings. If multiple concept uris are provided, resulting events have to be about *all* of them. To obtain a concept uri using a concept label use `EventRegistry.getConceptUri()`.
* `sourceUri`: find events that contain one or more articles that have been written by a news source sourceUri. If multiple sources are provided, resulting events have to be contain articles from *all* provided sources. Source uri for a given news source name can be obtained using `EventRegistry.getNewsSourceUri()`.
* `locationUri`: find events that occured at a particular location. Location uri can either be a city or a country. If multiple locations are provided, resulting events have to match *any* of the locations. Location uri for a given name can be obtained using `EventRegistry.getLocationUri()`.
* `categoryUri`: find events that are assigned into a particular category. If multiple categories are provided, resulting events have to be assigned to *any* of the categories.
A category uri can be obtained from a category name using `EventRegistry.getCategoryUri()`.
* `lang`: find events for which we found articles in the specified language. 
If more than one language is specified, resulting events has to be reported in *any* of the languages. 
* `dateStart`: find events that occured on or after dateStart. Date should be provided in YYYY-MM-DD format, `datetime.time` or `datetime.datetime`.
* `dateEnd`: find events that occured before or on dateEnd. Date should be provided in YYYY-MM-DD format, `datetime.time` or `datetime.datetime`.
* `minArticlesInEvent`: find events that have been reported in at least `minArticlesInEvent` articles (regardless of language)
* `maxArticlesInEvent`: find events that have not been reported in more than `maxArticlesInEvent` articles (regardless of language)
* `dateMentionStart`: find events where articles explicitely mention a date that is equal or greater than `dateMentionStart`.
* `dateMentionEnd`: find events where articles explicitely mention a date that is lower or equal to `dateMentionEnd`.
* `ignoreKeywords`: ignore events where articles about the event mention all provided keywords
* `ignoreConceptUri`: ignore events that are about all provided concepts
* `ignoreLang`: ignore events that are reported in any of the provided languages
* `ignoreLocationUri`: ignore events that occured in any of the provided locations. A location can be a city or a place
* `ignoreSourceUri`: ignore events that have have articles which have been written by all specified news sources
* `categoryIncludeSub`: when a category is specified using `categoryUri`, should also all subcategories be included?
* `ignoreCategoryIncludeSub`: when a category is specified using `ignoreCategoryUri`, should also all subcategories be included?

**Methods**

`QueryEvents` class provides additional methods that can be used to specify relevant query information. Conditons can also be added using methods such as `addConcept(conceptUri)`, `addLocation(locationUri)`, `addCategory(categoryUri)`, `addNewsSource(sourceUri)`, `addKeyword(keyword)` and `setDateLimit(startDate, endDate)`.

`setEventUriList(uriList)` is a special method where you can specify the set of event URIs that you want to use as the result. In this case, all query conditions are ignored and this set is used as the resulting set. All the return information about the events will be based on this set of events.

###Returned information

When executing the query, there will be a set of events that will match the specified criteria. What information about these events is to be returned however still needs to be determined. Do you want to get the list of matching events? Maybe just the timeline when they happened? Maybe information where they happened?

The information to be returned by the matching events is determined by calling the `addRequestedResult` method. The `addRequestedResult` accepts as an argument an instance that has a base class `RequestEvents`. Below are the classes that can be specified in the `addRequestedResult` calls:

**RequestEventsInfo**

```python
RequestEventsInfo(page = 1, 
        count = 20, 
        sortBy = "date", sortByAsc = False,
        returnInfo = ReturnInfo())
```

`RequestEventsInfo` class provides detailed information about the resulting events.
* `page`: determines the page of the results to return (starting from 1)
* `count`: determines the number of events to return. Max events that can be returned per call is 200.
* `sortBy`: sets the order in which the resulting events are first sorted, before returning. Options: `date` (by event date), `rel` (relevance to the query), `size` (number of articles), `socialScore` (amount of shares in social media)
* `sortByAsc`: should the results be sorted in ascending order
* `returnInfo`: sets the properties of various types of data that is returned (events, concepts, categories, ...)


**RequestEventsUriList**

`RequestEventsUriList` returns a simple list of event uris that match criteria. Useful if you wish to obtain the full list in a single query.


**RequestEventsTimeAggr**

`RequestEventsTimeAggr` computes how the resulting events are distributed over time.


**RequestEventsKeywordAggr**

`RequestEventsKeywordAggr` returns the keywords that summarize the best the resulting events.


**RequestEventsLocAggr**

`RequestEventsLocAggr` returns the information about the locations of the resulting events.


**RequestEventsLocTimeAggr**

`RequestEventsLocTimeAggr` provides combined details about the location and time of the resulting events.


**RequestEventsConceptGraph**

```python
RequestEventsConceptGraph(conceptCount = 25, 
        linkCount = 50, 
        eventsSampleSize = 500, 
        returnInfo = ReturnInfo())
```

`RequestEventsConceptGraph` returns a graph of concepts. Concepts are connected if they frequently occuring in the same events
* `conceptCount`: number of top concepts (nodes) to return
* `linkCount`: number of edges in the graph
* `eventsSampleSize`: on what sample of events should the graph be computed
* `returnInfo`: the details about the types of return data to include


**RequestEventsConceptMatrix**

```python
RequestEventsConceptMatrix(conceptCount = 25, 
        measure = "pmi", 
        eventsSampleSize = 500, 
        returnInfo = ReturnInfo())
```

`RequestEventsConceptGraph` computes a matrix of concepts and their dependencies. For individual concept pairs 
it returns how frequently they co-occur in the resulting events and how "surprising" this is, based on the frequency of individual concepts.
* `measure`: the measure to be used for computing the "surprise factor". Options: `pmi` (pointwise mutual information), `pairTfIdf` (pair frequence * IDF of individual concepts), `chiSquare`.
* `eventsSampleSize`: on what sample of events should the graph be computed
* `returnInfo`: the details about the types of return data to include


**RequestEventsConceptTrends**

```python
RequestEventsConceptTrends(conceptCount = 10, 
        returnInfo = ReturnInfo())
```

`RequestEventsConceptTrends` provides a list of most popular concepts in the results and how they daily trend over time
* `conceptCount`: number of top concepts to return


**RequestEventsSourceAggr**

```python
RequestEventsSourceAggr(sourceCount = 30,
        returnInfo = ReturnInfo())
```

`RequestEventsSourceAggr` provides a list of top news sources that have written the most articles in the resulting events
* `sourceCount`: number of top news sources to return


**RequestEventsDateMentionAggr**

`RequestEventsDateMentionAggr` provides information about the dates that have been found mentioned in the resulting events.


**RequestEventsEventClusters**

```python
RequestEventsEventClusters(keywordCount = 30, 
        maxEventsToCluster = 10000,
        returnInfo = ReturnInfo())
```

`RequestEventsEventClusters` clusters the resulting events based on the event concepts. The resulting events are clustered repeatedly using 2-means clustering in order to provide a hierarchical view of the data. 
* `keywordCount`: sets the number of keywords that will be returned for each cluster on each level.
* `maxEventsToCluster`: determines the maximum number of events that will be clustered.


**RequestEventsCategoryAggr**

`RequestEventsCategoryAggr` returns information about what categories are the resulting events about.
