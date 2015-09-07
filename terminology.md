#Terminology

Event Registry imports news articles with extensive set of meta-data and extracts additional information, such as events and stories. All this information is available to be returned as the result of the various web requests. We will start from the basic to more complex ones.

## Article

An article is a news article that we collect and import using the [Newsfeed](http://newsfeed.ijs.si/) service. Articles are collected using RSS feeds and contain properties such as *title*, *body*, *date*, *time*, *source* (news publisher), *image*, a list of *concepts* (see below), a list of *categories* (see below), a list of *extracted dates* (dates mentioned in the article) and others. 

## Concept

A concept is an annotation that can be assigned to an article, story or event. Concepts can represent entities (people, locations, organizations) or non-entities/keywords (things such as *table*, *personal computer*, *toy*, *robot*, ...). All concepts have a unique ID called [URI](https://en.wikipedia.org/wiki/Uniform_resource_identifier). In Event Registry we use Wikipedia's URLs as concept URIs. The concept URI for Barack Obama is for example https://en.wikipedia.org/wiki/Barack_Obama. Each concept can have various properties, such as *labels in different languages*, *synonyms*, *image* and *description*. Concepts are very important since they allow you to search for things based on the thing itself and not based on it's label. For example, if you want to find all articles that mention White House, you can not use the keyword "White House" to find articles in Spanish, since there it is pronounces "Casa Blanca". If you use the concept URI for White House (https://en.wikipedia.org/wiki/White_House) you can however retrieve mentions of White House in all languages.

As mentioned, concepts as assigned to articles, stories and events. A concept is associated with the article if it is mentioned in it. There is also a score assigned to the mentioned concept which is in the range between 1 (concept is not very relevant for the article) and 5 (concept is very relevant for the article). Similarly, a concept can be associated with a story or event. The score assigned to the concept in this case represents the importance of the concept for the story/event and can be in range 0 - 100.

## Category

Event Registry uses a taxonomy of categories from [DMOZ](http://www.dmoz.org/). The DMOZ taxonomy has over 1 million categories organized into several levels. In Event Registry we use only the top 3 levels of taxonomy which amounts to about 50.000 categories. Each category has a unique identified (URI) that can be used when querying. 

## Source

Each article has a news source. A news source can have properties such as *URI* (host name), *title*, *description*, *location* (geographical location) and *importance*.

## Location

A location in Event Registry stands for a geographical location and can be assigned to certain concepts (those that represent locations) and news sources (location of the source). Information about geographical locations are obtained from [GeoNames](http://www.geonames.org/). Information that can be returned about a geographical location includes *GeoNames id*, *wiki url* (url of the corresponding Wikipedia page), *population*, *geo location*, *area*, *continent* and others.

## Story




