In order to search for articles in Event Registry we provide two classes - `QueryArticles` and `QueryArticlesIter`. Both classes can be used to find articles using a set of various types of search conditions.

The class `QueryArticlesIter` is meant to obtain an iterator, that makes it easy to iterate over all articles that match the search conditions. Alternatively, the `QueryArticles` class can be used to obtain a broader range of information about the matching articles in various forms. In case of `QueryArticles`, the results can be not only the list of articles, but also a time distribution when articles were published, distribution of top news sources that wrote the matching articles, top concepts mentioned in the articles, etc.

The returned information about articles follows the [Article data model](Data-models#article-data-model).

##QueryArticlesIter

**Example of usage**

Before describing the class, here is a simple full example that prints the list of all articles that mention George Clooney:

```python
from eventregistry import *
er = EventRegistry(apiKey = YOUR_API_KEY)
q = QueryArticlesIter(conceptUri = er.getConceptUri("George Clooney"))
for article in q.execQuery(er):
    print article
```

**Constructor**

`QueryArticlesIter` is a derived class from `QueryArticles`. It's constructor can accept the following arguments:

```python
QueryArticlesIter(keywords = "",
        conceptUri = [],
        sourceUri = [],
        locationUri = [],
        categoryUri = [],
        lang = [],
        dateStart = "",
        dateEnd = "",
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

The parameters for which you don't specify a value will be ignored. In order for the query to be valid (=it can be executed by Event Registry), it has to have at least one positive condition (conditions that start with `ignore*` do not count as positive conditions). The meaning of the arguments is the following

* `keywords`: find articles that mention all the specified keywords.
        In case of multiple keywords, separate them with space. Example: "apple iphone".
* `conceptUri`: find articles where the concept with concept URI is mentioned.
        A single concept URI can be provided as a string, multiple concept URIs can be provided as a list of strings.
        If multiple concept URIs are provided, resulting articles have to mention *all* of them.
        To obtain a concept URI using a concept label use `EventRegistry.getConceptUri()`.
* `sourceUri`: find articles that were written by a news source sourceUri.
        If multiple sources are provided, resulting articles have to be written by *any* of the provided news sources.
        Source URI for a given news source name can be obtained using `EventRegistry.getNewsSourceUri()`.
* `locationUri`: find articles that describe an event that occured at a particular location.
        Location URI can either be a city or a country.
        If multiple locations are provided, resulting articles have to match *any* of the locations.
        Location URI for a given name can be obtained using `EventRegistry.getLocationUri()`.
* `categoryUri`: find articles that are assigned into a particular category.
        If multiple categories are provided, resulting articles have to be assigned to *any* of the categories.
        A category URI can be obtained from a category name using `EventRegistry.getCategoryUri()`.
* `lang`: find articles that are written in the specified language.
        If more than one language is specified, resulting articles has to be written in *any* of the languages.
* `dateStart`: find articles that were written on or after dateStart. Date should be provided in YYYY-MM-DD format, `datetime.time` or `datetime.datetime`.
* `dateEnd`: find articles that occured before or on dateEnd. Date should be provided in YYYY-MM-DD format, `datetime.time` or `datetime.datetime`.
* `dateMentionStart`: find articles that explicitly mention a date that is equal or greater than `dateMentionStart`.
* `dateMentionEnd`: find articles that explicitly mention a date that is lower or equal to `dateMentionEnd`.
* `ignoreKeywords`: ignore articles that mention all provided keywords
* `ignoreConceptUri`: ignore articles that mention all provided concepts
* `ignoreLocationUri`: ignore articles that occured in any of the provided locations. A location can be a city or a place
* `ignoreSourceUri`: ignore articles that have been written by *any* of the specified news sources
* `ignoreLang`: ignore articles that are written in *any* of the provided languages
* `categoryIncludeSub`: when a category is specified using `categoryUri`, should also all subcategories be included?
* `ignoreCategoryIncludeSub`: when a category is specified using `ignoreCategoryUri`, should also all subcategories be included?


**Methods**

The class has two main methods: `count()` and `execQuery()`.

`count(er)` simply returns the number of articles that match the specified conditions. `er` is the instance of
`EventRegistry` class.

`execQuery` method has the following format:

```python
execQuery(er,
        sortBy = "rel",
        sortByAsc = False,
        returnInfo = ReturnInfo(),
        articleBatchSize = 200)
```

* `er`: instance of the `EventRegistry` class
* `sortBy`: sets the order in which the resulting articles are sorted, before returning. Options: `id` (internal id), `date` (publishing date), `cosSim` (closeness to the centroid of the associated event), `fq` (relevance to the query), `socialScore` (total shares on social media).
* `sortByAsc`: should the results be sorted in ascending order
* `returnInfo`: sets the properties of various types of data that is returned (events, concepts, categories, ...). See [details](#ReturnInfo-class).


##QueryArticles

**Example of usage**

Before describing the `QueryArticles()` class and the details that can be requested, let's look at an example of it's usage:

```python
from eventregistry import *
er = EventRegistry(apiKey = YOUR_API_KEY)
q = QueryArticles()
# set the date limit of interest
q.setDateLimit(datetime.date(2014, 4, 16), datetime.date(2014, 4, 28))
# find articles mentioning the company Apple
q.addConcept(er.getConceptUri("Apple"))
# return the list of top 30 articles, including the concepts, categories and article image
q.addRequestedResult(RequestArticlesInfo(page = 1, count = 30,
    returnInfo = ReturnInfo(articleInfo = ArticleInfoFlags(concepts = True, categories = True, image = True))))
res = er.execQuery(q)
```

The returned information about articles in `ret` follows the [Article data model](Data-models#article-data-model).

**Constructor**

`QueryArticles` constructor accepts the following arguments:

```python
QueryArticles(keywords = "",
        conceptUri = [],
        sourceUri = [],
        locationUri = [],
        categoryUri = [],
        lang = [],
        dateStart = "",
        dateEnd = "",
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

The parameters for which you don't specify a value will be ignored. In order for the query to be valid (=it can be executed by Event Registry), it has to have at least one positive condition (conditions that start with `ignore*` do not count as positive conditions). The meaning of the arguments is the following

* `keywords`: find articles that mention all the specified keywords.
        In case of multiple keywords, separate them with space. Example: "apple iphone".
* `conceptUri`: find articles where the concept with concept URI is mentioned.
        A single concept URI can be provided as a string, multiple concept URIs can be provided as a list of strings.
        If multiple concept URIs are provided, resulting articles have to mention *all* of them.
        To obtain a concept URI using a concept label use `EventRegistry.getConceptUri()`.
* `sourceUri`: find articles that were written by a news source sourceUri.
        If multiple sources are provided, resulting articles have to be written by *any* of the provided news sources.
        Source URI for a given news source name can be obtained using `EventRegistry.getNewsSourceUri()`.
* `locationUri`: find articles that describe an event that occured at a particular location.
        Location URI can either be a city or a country.
        If multiple locations are provided, resulting articles have to match *any* of the locations.
        Location URI for a given name can be obtained using `EventRegistry.getLocationUri()`.
* `categoryUri`: find articles that are assigned into a particular category.
        If multiple categories are provided, resulting articles have to be assigned to *any* of the categories.
        A category URI can be obtained from a category name using `EventRegistry.getCategoryUri()`.
* `lang`: find articles that are written in the specified language.
        If more than one language is specified, resulting articles has to be written in *any* of the languages.
* `dateStart`: find articles that were written on or after dateStart. Date should be provided in YYYY-MM-DD format, `datetime.time` or `datetime.datetime`.
* `dateEnd`: find articles that occured before or on dateEnd. Date should be provided in YYYY-MM-DD format, `datetime.time` or `datetime.datetime`.
* `dateMentionStart`: find articles that explicitly mention a date that is equal or greater than `dateMentionStart`.
* `dateMentionEnd`: find articles that explicitly mention a date that is lower or equal to `dateMentionEnd`.
* `ignoreKeywords`: ignore articles that mention all provided keywords
* `ignoreConceptUri`: ignore articles that mention all provided concepts
* `ignoreLocationUri`: ignore articles that occured in any of the provided locations. A location can be a city or a place
* `ignoreSourceUri`: ignore articles that have been written by *any* of the specified news sources
* `ignoreLang`: ignore articles that are written in *any* of the provided languages
* `categoryIncludeSub`: when a category is specified using `categoryUri`, should also all subcategories be included?
* `ignoreCategoryIncludeSub`: when a category is specified using `ignoreCategoryUri`, should also all subcategories be included?

**Methods**

`QueryArticles` class provides additional methods that can be used to specify relevant query information. Conditons can also be added using methods such as `addConcept(conceptUri)`, `addLocation(locationUri)`, `addCategory(categoryUri)`, `addNewsSource(sourceUri)`, `addKeyword(keyword)` and `setDateLimit(startDate, endDate)`.

`setArticleIdList(idList)` is a special method where you can specify the set of article IDs that you want to use as the result. In this case, all query conditions are ignored and this set is used as the resulting set. All the return information about the articles will be based on this set of articles.

###Returned information

When executing the query, there will be a set of articles that will match the specified criteria. What information about these articles is to be returned however still needs to be determined. Do you want to get the details about these articles? Are you interested in the top concepts mentioned in them? Maybe news sources?

The information to be returned about the matching articles is set by calling the `addRequestedResult` method. The `addRequestedResult` accepts as an argument an instance that has a base class `RequestArticles`. Below are the classes that can be specified in the `addRequestedResult` calls:

**RequestArticlesInfo**

```python
RequestArticlesInfo(page = 1,
        count = 20,
        sortBy = "date", sortByAsc = False,
        returnInfo = ReturnInfo())
```

`RequestArticlesInfo` class provides detailed information about the resulting articles.
* `page`: determines the page of the results to return (starting from 1)
* `count`: determines the number of articles to return. Max articles that can be returned per call is 200.
* `sortBy`: sets the order in which the resulting articles are first sorted, before returning. Options: `id` (internal id), `date` (publishing date), `cosSim` (closeness to the event centroid), `fq` (relevance to the query), `socialScore` (total shares on social media), `facebookShares` (Facebook shares), `twitterShares` (Twitter shares)
* `sortByAsc`: should the results be sorted in ascending order
* `returnInfo`: sets the properties of various types of data that is returned (concepts, categories, news sources, ...). See [details](#ReturnInfo-class).


**RequestArticlesUriList**

`RequestArticlesUriList` returns a simple list of article URIs that match criteria. Useful if you wish to obtain the full list in a single query.


**RequestArticlesIdList**

`RequestArticlesIdList` returns a simple list of article IDs that match criteria. Useful if you wish to obtain the full list in a single query.


**RequestArticlesTimeAggr**

`RequestArticlesTimeAggr` returns information how the distribution of the resulting articles per time.


**RequestArticlesConceptAggr**

`RequestArticlesConceptAggr` returns a list of top concepts that are mentioned the most in the resulting articles


**RequestArticlesSourceAggr**

`RequestArticlesSourceAggr` provides a list of top news sources that have written the most articles in the results


**RequestArticlesCategoryAggr**

`RequestArticlesCategoryAggr` returns information about what categories are the resulting articles about.


**RequestArticlesKeywordAggr**

```python
RequestArticlesKeywordAggr(lang = "eng",
        articlesSampleSize = 500)
```

`RequestArticlesKeywordAggr` returns the keywords that summarize the best the resulting articles.
* `lang`: determines the language for which to compute the keywords. Articles in other languages will be ignored
* `articlesSampleSize`: the sample size of articles on which to compute the keywords.


**RequestArticlesConceptGraph**

```python
RequestArticlesConceptGraph(conceptCount = 25,
        linkCount = 50,
        sampleSize = 500,
        returnInfo = ReturnInfo())
```

`RequestArticlesConceptGraph` returns a graph of concepts. Concepts are connected if they frequently occuring in the same articles.
* `conceptCount`: number of top concepts (nodes) to return
* `linkCount`: number of edges in the graph
* `sampleSize`: on what sample of articles should the graph be computed
* `returnInfo`: the details about the types of return data to include. See [details](#ReturnInfo-class).


**RequestArticlesConceptMatrix**

```python
RequestArticlesConceptMatrix(conceptCount = 25,
        measure = "pmi",
        sampleSize = 500,
        returnInfo = ReturnInfo())
```

`RequestArticlesConceptMatrix` computes a matrix of concepts and their dependencies. For individual concept pairs
it returns how frequently they co-occur in the resulting articles and how "surprising" this is, based on the frequency of individual concepts.
* `conceptCount`: the number of concepts on which to compute the matrix
* `measure`: the measure to be used for computing the "surprise factor". Options: `pmi` (pointwise mutual information), `pairTfIdf` (pair frequence * IDF of individual concepts), `chiSquare`.
* `sampleSize`: on what sample of articles should the matrix be computed
* `returnInfo`: the details about the types of return data to include. See [details](#ReturnInfo-class).


**RequestArticlesConceptTrends**

```python
RequestArticlesConceptTrends(conceptCount = 10,
        returnInfo = ReturnInfo())
```

`RequestArticlesConceptTrends` provides a list of most popular concepts in the results and how they daily trend over time
* `conceptCount`: number of top concepts to return
* `returnInfo`: the details about the types of return data to include. See [details](#ReturnInfo-class).


**RequestArticlesDateMentionAggr**

`RequestArticlesDateMentionAggr` provides information about the dates that have been found mentioned in the resulting articles.
