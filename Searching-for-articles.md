In order to find articles in Event Registry we provide the `QueryArticles` class. The articles that will be computed as the result of the query have to match all specified conditions. 

Before describing the `QueryArticles()` class and the details that can be requested, let's look at an example of it's usage:

**Example**

```python
from eventregistry import *
er = EventRegistry()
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

The returned information about articles follows the [Article data model](Data-models#article-data-model).

##QueryArticles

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

If a parameter value equals to the default value then it is ignored. In order for the query to be valid (=it can be executed by Event Registry), it has to have at least one positive condition (conditions that start with `ignore*` do not count as positive conditions). The meaning of the arguments is the following

* `keywords`: find articles that mention all the specified keywords. 
        In case of multiple keywords, separate them with space. Example: "apple iphone".
* `conceptUri`: find articles where the concept with concept uri is mentioned. 
        A single concept uri can be provided as a string, multiple concept uris can be provided as a list of strings.
        If multiple concept uris are provided, resulting articles have to mention *all* of them.
        To obtain a concept uri using a concept label use `EventRegistry.getConceptUri()`.
* `sourceUri`: find articles that were written by a news source sourceUri.
        If multiple sources are provided, resulting articles have to be written by *any* of the provided news sources.
        Source uri for a given news source name can be obtained using `EventRegistry.getNewsSourceUri()`.
* `locationUri`: find articles that describe an event that occured at a particular location. 
        Location uri can either be a city or a country. 
        If multiple locations are provided, resulting articles have to match *any* of the locations.
        Location uri for a given name can be obtained using `EventRegistry.getLocationUri()`.
* `categoryUri`: find articles that are assigned into a particular category.
        If multiple categories are provided, resulting articles have to be assigned to *any* of the categories.
        A category uri can be obtained from a category name using `EventRegistry.getCategoryUri()`.
* `lang`: find articles that are written in the specified language. 
        If more than one language is specified, resulting articles has to be written in *any* of the languages. 
* `dateStart`: find articles that were written on or after dateStart. Date should be provided in YYYY-MM-DD format, `datetime.time` or `datetime.datetime`.
* `dateEnd`: find articles that occured before or on dateEnd. Date should be provided in YYYY-MM-DD format, `datetime.time` or `datetime.datetime`.
* `dateMentionStart`: find articles that explicitely mention a date that is equal or greater than `dateMentionStart`.
* `dateMentionEnd`: find articles that explicitely mention a date that is lower or equal to `dateMentionEnd`.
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
* `returnInfo`: sets the properties of various types of data that is returned (concepts, categories, news sources, ...)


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
RequestArticlesKeywordAggr(lang = "eng", articlesSampleSize = 500)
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
* `returnInfo`: the details about the types of return data to include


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
* `returnInfo`: the details about the types of return data to include


**RequestArticlesConceptTrends**

```python
RequestArticlesConceptTrends(conceptCount = 10, 
        returnInfo = ReturnInfo())
```

`RequestArticlesConceptTrends` provides a list of most popular concepts in the results and how they daily trend over time
* `conceptCount`: number of top concepts to return


**RequestArticlesDateMentionAggr**

`RequestArticlesDateMentionAggr` provides information about the dates that have been found mentioned in the resulting articles.
