When you make a query and ask for a list of articles or events, you will see a parameter named `returnInfo` which expects an instance of a class of type `ReturnInfo`. Similarly, the parameter appears for several other query types, such as trending concepts or info about sources or categories.

`ReturnInfo` is a class that can be used to specify which properties should be returned for each returned data type (events, articles, concepts, ...). The format in which different properties for individual data types are returned is described in detail in the [Data Models](Data-models) page. The `ReturnInfo` class is just used to specify if a certain property should be included in the returned output or not. The constructor of the class accepts the following arguments:

```python
ReturnInfo(
    articleInfo = ArticleInfoFlags(),             # details about the articles to return
    eventInfo = EventInfoFlags(),                 # details about the events to return
    sourceInfo = SourceInfoFlags(),               # details about the news sources to return
    categoryInfo = CategoryInfoFlags(),           # details about the categories to return
    conceptInfo = ConceptInfoFlags(),             # details about the concepts to return
    locationInfo = LocationInfoFlags(),           # details about the locations to return
    storyInfo = StoryInfoFlags(),                 # details about the stories to return
    mentionInfo = MentionInfoFlags(),             # details about the mentions to return
    conceptFolderInfo = ConceptFolderInfoFlags()) # details about the concept folders to return
```
For each of the data types, the default flags are set to return the most common set of parameters. In most cases you will not need to modify them. The actual default value of each of the constructor arguments is `None`, which is interpreted as the default flags shown above.

An example that requests the first 1000 characters of the article body, together with the concepts (with their labels in English and German) and categories of the articles:

```python
from eventregistry import *
er = EventRegistry(apiKey = YOUR_API_KEY)
returnInfo = ReturnInfo(
    articleInfo = ArticleInfoFlags(bodyLen = 1000, concepts = True, categories = True),
    conceptInfo = ConceptInfoFlags(lang = ["eng", "deu"]))
q = QueryArticlesIter(keywords = "Tesla")
for art in q.execQuery(er, returnInfo = returnInfo, maxItems = 10):
    print(art["title"], [concept["label"] for concept in art["concepts"]])
```

## Unknown and misspelled flags

Beside the arguments listed on this page, the `*InfoFlags` classes also accept other keyword arguments. They are sent to the server as they are, which makes it possible to use a flag that the API supports, but the class does not list. Such a flag has to be given with the full name of the API parameter. The full API names of the listed arguments are accepted as well, for example `ArticleInfoFlags(includeArticleConcepts = True)` is the same as `ArticleInfoFlags(concepts = True)`.

Since the server silently ignores the flags that it does not know, a misspelled flag would have no effect. Since version 11.0 the classes therefore check the names:

* an argument that differs from a known one only in the letter case (e.g. `bodylen` instead of `bodyLen`) raises a `TypeError`,
* for any other unknown argument a warning is logged (to the `eventregistry` logger) and the argument is sent to the server. Arguments with the full name of an API parameter (starting with `include`) are sent without a warning.

Note that not all specified types are relevant for all requests. For example, if you are requesting a stream of new articles, then parameters about events (`eventInfo`) will be ignored since your output will not include any events.

We will now describe the individual settings that you can set in order to determine which properties to retrieve.

## ArticleInfoFlags

Specifies what information about an article should be returned by the API call. The default constructor for `ArticleInfoFlags` looks as follows:

```python
ArticleInfoFlags(bodyLen = -1,
    basicInfo = True,
    title = True,
    body = True,
    url = True,
    eventUri = True,
    authors = True,
    concepts = False,
    categories = False,
    links = False,
    videos = False,
    image = True,
    socialScore = False,
    sentiment = True,
    location = False,
    extractedDates = False,
    originalArticle = False,
    storyUri = False)
```

* `bodyLen`: determines the maximum length of the article body (use -1 for full body (default), 0 for empty)
* `basicInfo`: core article information
* `title`: article title
* `body`: article body
* `url`: article URL
* `eventUri`: URI of the event to which the article belongs
* `authors`: the list of authors of the news article
* `concepts`: the list of concepts mentioned in the article. Properties are set by `ConceptInfoFlags()`.
* `categories`: the list of categories assigned to the article. Properties are set by `CategoryInfoFlags()`.
* `links`: links identified in the news article
* `videos`: URLs to the videos identified in the article
* `image`: URL to the image associated with the article
* `socialScore`: information about the number of times the article was shared on different social media
* `sentiment`: article sentiment
* `location`: the geographic location that the event mentioned in the article is about. Properties are set by `LocationInfoFlags()`.
* `extractedDates`: the list of dates found mentioned in the article
* `originalArticle`: if the article is a duplicate, this will provide information about the original article. Properties are set by `ArticleInfoFlags()`.
* `storyUri`: URI of the story (cluster) to which the article belongs


## EventInfoFlags

Specifies what information about an event should be returned by the API call. The default constructor for `EventInfoFlags` looks as follows:

```python
EventInfoFlags(title = True,
    summary = True,
    articleCounts = True,
    concepts = True,
    categories = True,
    location = True,
    date = True,
    commonDates = False,
    infoArticle = False,
    stories = False,
    socialScore = False,
    imageCount = 0)
```

* `title`: return the title of the event
* `summary`: return the summary of the event
* `articleCounts`: return the number of articles that are assigned to the event
* `concepts`: return information about the main concepts related to the event. Properties are set by `ConceptInfoFlags()`.
* `categories`: return information about the categories related to the event. Properties are set by `CategoryInfoFlags()`.
* `location`: return the location where the event occurred. Properties are set by `LocationInfoFlags()`.
* `date`: return information about the date of the event
* `commonDates`: return the dates that were commonly found in the articles about the event
* `infoArticle`: return the article from which we have extracted the title and summary of the event
* `stories`: return the list of stories (clusters) that are about the event. Properties are set by `StoryInfoFlags()`.
* `socialScore`: score computed based on how frequently the articles in the event were shared on social media
* `imageCount`: number of images to be returned for an event


## SourceInfoFlags

Specifies what information about a news source should be returned by the API call. The default constructor for `SourceInfoFlags` looks as follows:

```python
SourceInfoFlags(title = True,
    description = False,
    location = False,
    ranking = False,
    image = False,
    socialMedia = False)
```

* `title`: the title of the news source
* `description`: description of the news source
* `location`: geographic location of the news source. Properties are set by `LocationInfoFlags()`.
* `ranking`: obtain various rankings of the news source
* `image`: image and thumb image for the news source
* `socialMedia`: social media accounts for the news source


## CategoryInfoFlags

Specifies what information about a category should be returned by the API call. The default constructor for `CategoryInfoFlags` looks as follows:

```python
CategoryInfoFlags(trendingScore = False)
```

* `trendingScore`: information about how the category is currently trending. The score is computed as Pearson residual by comparing the trending of the category in the last 2 days compared to the last 14 days


## ConceptInfoFlags

Specifies what information about a concept should be returned by the API call. The default constructor for `ConceptInfoFlags` looks as follows:

```python
ConceptInfoFlags(type = "concepts",
    lang = "eng",
    label = True,
    synonyms = False,
    image = False,
    description = False,
    trendingScore = False,
    maxConceptsPerType = 20)
```

* `type`: which types of concepts should be provided in events, stories, ... Options: *person*, *loc*, *org*, *wiki* (non-entities), *concepts* (=person+loc+org+wiki), *conceptClass*, *conceptFolder*
* `lang`: in which languages should be the labels for provided concepts
* `label`: return label(s) of the concept
* `synonyms`: return concept synonyms (if any)
* `image`: provide an image associated with the concept
* `description`: description of the concept
* `trendingScore`: information about how the concept is currently trending. The score is computed as Pearson residual by comparing the trending of the concept in the last 2 days compared to the last 14 days
* `maxConceptsPerType`: the maximum number of concepts to return per concept type



## LocationInfoFlags

Specifies what information about a geographic location should be returned by the API call.
Locations are sub-types of concepts so this information is always provided as a `location` property in concept information. `country*` flags are taken into account when the locations represent countries. Similarly `place*` flags are relevant when the location is a place (city, area, ...)
The default constructor for `LocationInfoFlags` looks as follows:

```python
LocationInfoFlags(label = True,
    wikiUri = False,
    geoNamesId = False,
    population = False,
    geoLocation = False,
    countryArea = False,
    countryDetails = False,
    countryContinent = False,
    placeFeatureCode = False,
    placeCountry = True)
```

* `label`: return label of the place/country
* `wikiUri`: return wiki url of the place/country
* `geoNamesId`: return geonames id for the place/country
* `population`: return the population of the place/country
* `geoLocation`: return geographic coordinates of the place/country
* `countryArea`: return geographic area of the country
* `countryDetails`: return additional details about the country
* `countryContinent`: return continent where the country is located
* `placeFeatureCode`: return the geonames feature code of the place
* `placeCountry`: return information about the country where the place is located


## MentionInfoFlags

Specifies what information about a [mention](Searching-for-mentions) should be returned by the API call. The default constructor for `MentionInfoFlags` looks as follows:

```python
MentionInfoFlags(basicInfo = True,
    slots = True,
    categories = False,
    frameworks = True)
```

* `basicInfo`: core information about the mention (sentence, event type, source article, ...)
* `slots`: the list of slots (mentioned entities) related to the mention
* `categories`: the list of categories associated with the article that contains the sentence from the mention
* `frameworks`: the list of frameworks (SDG, SASB, ESG) to which the event type of the mention belongs


## ConceptFolderInfoFlags

Specifies what information about a concept folder should be returned by the API call. The default constructor for `ConceptFolderInfoFlags` looks as follows:

```python
ConceptFolderInfoFlags(definition = False,
    owner = False)
```
* `definition`: return the complete definition of the concept folder
* `owner`: return information about the owner of the concept folder


## StoryInfoFlags

Specifies what information about a story (cluster) should be returned by the API call. The default constructor for `StoryInfoFlags` looks as follows:

```python
StoryInfoFlags(basicStats = True,
    location = True,
    date = False,
    title = False,
    summary = False,
    concepts = False,
    categories = False,
    medoidArticle = False,
    infoArticle = False,
    commonDates = False,
    socialScore = False,
    imageCount = 0)
```

* `basicStats`: core stats about the story
* `location`: the geographic location that the story is about. Properties are set by `LocationInfoFlags()`.
* `date`: date of the story
* `title`: the title of the story
* `summary`: summary of the story
* `concepts`: return information about the main concepts related to the story. Properties are set by `ConceptInfoFlags()`.
* `categories`: categories associated with the story. Properties are set by `CategoryInfoFlags()`.
* `medoidArticle`: the article that is closest to the center of the cluster of articles assigned to the story. Properties are set by `ArticleInfoFlags()`.
* `infoArticle`: the article from which the title and summary of the story were extracted. Properties are set by `ArticleInfoFlags()`.
* `commonDates`: dates that were frequently identified in the articles belonging to the story
* `socialScore`: score computed based on how frequently the articles in the story were shared on social media
* `imageCount`: number of images to be returned for a story
