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