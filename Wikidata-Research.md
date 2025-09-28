For this study, I wrote a prompt to ChatGPT and followed it. (Here is my prompt: I want to learn about Wikidata and perform some tests with its API, can you give me a tutorial? I would prefer using Python.) 

First of all, it explained Wikidata to me. Apparently, Wikidata is an open knowledge base that stores structured data used by Wikipedia. I wanted to try querying it via Wikipedia API and SPARQL endpoint. 

# Wikpedia API

 I started with this very basic API call to get information about Author Douglas Adams. 

```python
import requests

url = "https://www.wikidata.org/w/api.php"
params = {
    "action": "wbgetentities",
    "ids": "Q42",       # Douglas Adams
    "format": "json"
}

response = requests.get(url, params=params)
data = response.json()

print(data["entities"]["Q42"]["labels"]["en"]["value"])
```

I started getting this error: 

`json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)`

So, I added these prints to help me find the cause:

```python
print(response.status_code)
print(response.text)

```
```
403
Please set a user-agent and respect our robot policy https://w.wiki/4wJS. See also T400119.
```

I went to the given URL and read the policy. They reference the Wikimedia Foundation User-Agent Policy, so I read that as well. The guideline specify that when using a bot, I must include a User-Agent header and provide a way to be contacted. 

`User-Agent: CoolBot/0.0 (https://example.org/coolbot/; coolbot@example.org) `

Following their example, I updated my code accordingly:

```python
import requests

url = "https://www.wikidata.org/w/api.php"
params = {
    "action": "wbgetentities",
    "ids": "Q42",       # Douglas Adams
    "format": "json"
}

headers = {
    "User-Agent": "swe573-project/0.0 (https://github.com/eylul-commits/swe-573; eylul-commits)"
}

response = requests.get(url, params=params, headers=headers)

print(response.status_code)
print(response.text)

data = response.json()

print(data["entities"]["Q42"]["labels"]["en"]["value"])
```

It returned a very large response but I only needed the names and descriptions. I also wanted to format the JSON and save it to a text file.

```python
import requests, json

url = "https://www.wikidata.org/w/api.php"
params = {
    "action": "wbgetentities",
    "ids": "Q42",       # Douglas Adams
    "format": "json"
}

headers = {
    "User-Agent": "swe573-project (https://github.com/eylul-commits/swe-573; eylul-commits)"
}

response = requests.get(url, params=params, headers=headers)
data = response.json()

entity = data["entities"]["Q42"]

print(entity["labels"]["en"]["value"])        # name
print(entity["descriptions"]["en"]["value"])  # description

with open("douglas_adams.txt", "w", encoding="utf-8") as f:
    f.write(json.dumps(data, indent=4, ensure_ascii=False))
```
**It worked!**

I examined the *claims* in the data. Using the List of Properties (https://www.wikidata.org/wiki/Wikidata:List_of_properties) I looked up several of them. For example, property P31 ("instance of") has the value Q5, this means that Douglas Adams is classified as a human and references from multiple national libraries confirming this. Here is a small snippet of the data:

```
"P31": [
                    {
                        "mainsnak": {
                            "snaktype": "value",
                            "property": "P31",
                            "hash": "ad7d38a03cdd40cdc373de0dc4e7b7fcbccb31d9",
                            "datavalue": {
                                "value": {
                                    "entity-type": "item",
                                    "numeric-id": 5,
                                    "id": "Q5"
                                },
                                "type": "wikibase-entityid"
                            },
                            "datatype": "wikibase-item"
                        },

```


Property P21 ("sex or gender") has the value Q6581097, indicating he is male. Property P106 ("occupation") lists multiple roles: playwright (Q214917), screenwriter (Q28389) and novelist (Q6625963).

# SPARQL endpoint

For this section, I watched SPARQL tutorial ([Wikidata Query using SPARQL](https://www.youtube.com/watch?v=ua5tUfZUDuY)). I changed the objective a bit and tried to fetch a list of shipwrecks along with their coordiantes located in the Marmara Region. To get the entity of Marmara Region, I manually found a [ship](https://www.wikidata.org/wiki/Q698167) that was wrecked and located in Marmara. Using this I figured that "wd:Q155583" means Marmara Region.

I ran this query manually on the Wikidata Query Service to test it.

```SPARQL
SELECT DISTINCT ?ship ?coordinates WHERE {
  
  ?ship wdt:P31 wd:Q852190 .
  ?ship wdt:P625 ?coordinates .
  ?ship wdt:P706 wd:Q155583 .
        
}

```

Here is the output it returned:


```JSON
[
  {
    "ship": "http://www.wikidata.org/entity/Q2219090",
    "coordinates": "Point(28.075218 40.672371)"
  },
  {
    "ship": "http://www.wikidata.org/entity/Q1564927",
    "coordinates": "Point(26.3166428 40.0332832)"
  },
  {
    "ship": "http://www.wikidata.org/entity/Q1258822",
    "coordinates": "Point(26.1999531 40.0332718)"
  },
  {
    "ship": "http://www.wikidata.org/entity/Q1165641",
    "coordinates": "Point(26.2997913 40.0165443)"
  },
  {
    "ship": "http://www.wikidata.org/entity/Q1456648",
    "coordinates": "Point(26.2500172 40.0333366)"
  },
  {
    "ship": "http://www.wikidata.org/entity/Q118947907",
    "coordinates": "Point(28.9521389 41.0061188)"
  },
  {
    "ship": "http://www.wikidata.org/entity/Q7391683",
    "coordinates": "Point(30.5 41.15)"
  }
]

```

Following the tutorial, I added shipLabel:

```SPARQL
SELECT DISTINCT ?ship ?coordinates ?shipLabel WHERE {
  
  ?ship wdt:P31 wd:Q852190 .
  ?ship wdt:P625 ?coordinates .
  ?ship wdt:P706 wd:Q155583 .
  SERVICE wikibase:label{bd:serviceParam wikibase:language"[AUTO_LANGUAGE],en" .}
}
```

Here is the output including ship labels:

```JSON
[
  {
    "ship": "http://www.wikidata.org/entity/Q118947907",
    "coordinates": "Point(28.9521389 41.0061188)",
    "shipLabel": "Q118947907"
  },
  {
    "ship": "http://www.wikidata.org/entity/Q2219090",
    "coordinates": "Point(28.075218 40.672371)",
    "shipLabel": "HMAS AE2"
  },
  {
    "ship": "http://www.wikidata.org/entity/Q1258822",
    "coordinates": "Point(26.1999531 40.0332718)",
    "shipLabel": "HMS Goliath"
  },
  {
    "ship": "http://www.wikidata.org/entity/Q1456648",
    "coordinates": "Point(26.2500172 40.0333366)",
    "shipLabel": "HMS Triumph"
  },
  {
    "ship": "http://www.wikidata.org/entity/Q1564927",
    "coordinates": "Point(26.3166428 40.0332832)",
    "shipLabel": "HMS Irresistible"
  },
  {
    "ship": "http://www.wikidata.org/entity/Q1165641",
    "coordinates": "Point(26.2997913 40.0165443)",
    "shipLabel": "HMS Ocean"
  },
  {
    "ship": "http://www.wikidata.org/entity/Q7391683",
    "coordinates": "Point(30.5 41.15)",
    "shipLabel": "SM UC-13"
  }
]
```

