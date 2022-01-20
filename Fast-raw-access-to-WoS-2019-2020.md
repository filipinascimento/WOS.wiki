### WoS aggregated files
An alternative way to access the content of the processed WoS json files is by using the aggregated version which are available in:
```bash
/gpfs/sciencegenome/AuthorDynamics/WoS/WoSAggregatedData2019_ALL.bgz
```
and
```bash
/gpfs/sciencegenome/AuthorDynamics/WoS/WoSAggregatedData2020_ALL.bgz
```

These files include all the json but compressed to a seekable bgz file. The package WOS (temporary name) can be used to access these files. 

### Installation 
First install it using `pip`:
```bash
pip install git+https://github.com/filipinascimento/WOS.git -U
```

### Example usage
The files are accessible by reading each entry in the file using:

```python
import WOS

reader = WOS.DatabaseReader(<PATH TO THE BGZ FILES>)
while True:
  articles = reader.readNextArticles(100)
  if(not articles):
    break
  for article in articles:
  
    # do your stuff with the article
  
reader.close()
```

By accessing them this way, it takes about 1~2 hours to process the entire dataset.

You should expect `74883966` entries for the 2019 dataset and `78395509` for the 2020 version.


### Example on how to obtain abstracts and WoS IDs from the Web of Science aggregated Data

```python
import WOS
from pathlib import Path

WoSAggregatedDataFilepath = Path("/gpfs/sciencegenome/AuthorDynamics/WoS/")
abstracts = []
articleIDs = []
reader = WOS.DatabaseReader(WoSAggregatedDataFilepath/("WoSAggregatedData2020_ALL.bgz"))
while True:
    articles = reader.readNextArticles(100)
    if(not articles):
        break
    for article in articles:
        articleAbstractText = ""
        if("abstract_text" in article):
            abstractData = article["abstract_text"]
            if("p" in abstractData):
                # joining paragraphs of the abstracts using spaces
                articleAbstractText = " ".join(abstractData["p"])

        articleID = article["UID"]
        # do your stuff with the article
        # for instance add to a list:
        articleIDs.append(articleID)
        abstracts.append(articleAbstractText)
        
reader.close()
```

### Random access to articles
Random access to articles based on their IDs are provided by using an index file currently in:

```bash
/gpfs/sciencegenome/AuthorDynamics/WoS/WoSAggregatedData2020_ALL_INDEX.bgz
```

In Python the index loads as a dictionary. Currently, the dictionary needs to be loaded in memory to work. Future versions should incorporate a perfect hash that will make this process easier.

Some helper functions are available to load and use the index files. To load an index use:

```python
indexDictionary = WOS.readIndicesDictionary(< INDEX FILE PATH >, showProgressbar=True)
```

The keys in the index dictionary are WOS IDs and the values are positions in the aggregated file (the positions are not necessarily sequential as BGZF is a compressed format).

```python
position = indexDictionary["WOS:000166186900024"] # 5
```

The entry can be retrieved by using the method `articleAt`:

```python
retrievedArticle = reader.articleAt(position)["UID"]
assert retrievedArticle == "WOS:000166186900024" # Ok
```

Full example:
```python
import WOS
from tqdm.auto import tqdm

reader = WOS.DatabaseReader(< WOS AGGREGATED FILE PATH>)

print("Loading index")
indexDictionary = WOS.readIndicesDictionary(< INDEX FILE PATH >, showProgressbar=True)

print("Validating index")
for UID, position in tqdm(indexDictionary.items()):
    assert UID == reader.articleAt(position)["UID"]
    assert int(position) == int(reader.articleAt(position)["_position"])

reader.close()

```




