Event Registry is a Python package that can be used to easily access the data available in the Event Registry (http://eventregistry.org/) through the provided API.

## Installation

Event Registry package can be installed using Python's pip installer. In the command line, simply type:

    pip install eventregistry

and the package should be installed. Alternatively, you can also clone the package from the GitHub repository at https://github.com/gregorleban/EventRegistry. After cloning it, open the command line and run:

    python setup.py install

### Validating installation

To ensure the package has been properly installed run python and type:

```python
import eventregistry
```

If you don't get any error messages then your installation has been successful.

### Updating the package

As features are added to the package you will need at some point to update it. In case you have downloaded the package from GitHub simply do a `git pull`. If you have installed it using the `pip` command, then simply run

	pip installl eventregistry --upgrade

## Three simple examples to get you started

**Obtaining a list of recently added/modified events**

```python
from eventregistry import *
er = EventRegistry()
print er.getRecentEvents(50)
```

**search for latest events related to Star Wars**

```python
from eventregistry import *
er = EventRegistry()
q = QueryEvents()
q.addConcept(er.getConceptUri("Star Wars"))   
q.addRequestedResult(RequestEventsInfo(sortBy = "date", count=10))   # return event details for last 10 events
print er.execQuery(q)
```

**what are the currently trending topics**

```python
from eventregistry import *
er = EventRegistry()
# top 10 trending concepts in the news
q = GetTrendingConcepts(source = "news", count = 10)
print er.execQuery(q)
```

## Where to next?

Depending on your interest and existing knowledge of the `eventregistry` package you can check different things:

**Terminology**. There are numerous terms in the Event Registry that you will constantly see. If you don't know what we mean by an *event*, *story* or *category*, you should definitely check the [Terminology page](terminology) first.
