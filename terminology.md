#Terminology

Event Registry imports news articles with extensive set of meta-data and extracts additional information, such as events and stories. All this information is available to be returned as the result of the various web requests. We will start from the basic to more complex ones.

## Article

An article is a news article that we collect and import using the [Newsfeed](http://newsfeed.ijs.si/) service. Articles are collected using RSS feeds and contain properties such as *title*, *body*, *date*, *time*, *source* (news publisher), *image*, a list of *concepts* (see below), a list of *categories* (see below), a list of *extracted dates* (dates mentioned in the article) and others. 

## Concept

A concept is an annotation that can be assigned to an article, story or event. Concepts can represent entities (people, locations, organizations) or non-entities/keywords (things such as *table*, *personal computer*, *toy*, *robot*, ...). All concepts have a unique ID called [URI](https://en.wikipedia.org/wiki/Uniform_resource_identifier). In Event Registry we use Wikipedia's URLs as concept URIs. The concept URI for Barack Obama is for example https://en.wikipedia.org/wiki/Barack_Obama. Each concept can have various properties, such as *labels in different languages*, *synonyms*, *image* and *description*. Concepts are very important since they allow you to search for things based on the thing itself and not based on it's label. For example, if you want to find all articles that mention White House, you can not use the keyword "White House" to find articles in Spanish, since there it is pronounces "Casa Blanca". If you use the concept URI for White House (https://en.wikipedia.org/wiki/White_House) you can however retrieve mentions of White House in all languages.