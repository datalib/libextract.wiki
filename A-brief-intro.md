Greetings! This is [@rodricios](https://github.com/rodricios), author of [eaiht](https://github.com/rodricios/eatiht), of which this repo is based off of. 

But that's not entirely true. This repo also has an even better algorithm nicknamed ``libextract.strategies.TABULAR``. Why is it better? Because with the following script, you can download, parse and visualize data from the web. 

Note: the example requires numpy, pandas, matplotlib.  Download [anaconda's easy installer](http://continuum.io/downloads) for the whole shebang. 

```python 
import re
from pandas import Series, DataFrame
import numpy as np
import pandas as pd
from requests import get

from libextract import extract
from libextract.strategies import TABULAR
from libextract.coretools import node_processor
from libextract.formatters import table_json

height_data = get("http://en.wikipedia.org/wiki/Human_height")

# the following is about the only "source-specific" 
# data-munging you have to do
@node_processor
def if_table(node):
    if node.tag == "table":
        table = table_json(node)
        for e, row in enumerate(table['Average female height']):
            
            s = re.split("^(.*)cm", row)
            s = "".join(s[:2]).strip()
            if s[0].isdigit():
                table['Average female height'][e] = float(s)
            else:
                table['Average female height'][e] = float('NaN')
       
        return table
    else:
        return node

strat = TABULAR

tabs = list(extract(height_data.content, strategy=strat))
table = tabs[0]

s = DataFrame.from_dict(table)
s = s.set_index('Country/Region')
s = s[np.isfinite(s['Average female height'])]

s10 = s.sort(columns='Average female height', ascending=True)

pd.options.display.mpl_style = 'default'
plt = s10.plot(kind='barh', 
         figsize=[20, 80], 
         legend=True,
         title="Countries Ranked by Average Female Height in cm.",
         xticks=list(range(201))[0::5],
         xlim=(140, 175))
```

And here's the output: 

![female heights sorted](http://i.imgur.com/CM9pmvw.png)

If you're wondering why there's multiple measurements for the same country, visit the wikipedia page libextract analyzed: [Human heights](http://en.wikipedia.org/wiki/Human_height).

What I am (with the generous help of [@Eeo Jun](https://github.com/eugene-eeo)) presenting with this library is a tool that hopefully helps **you** work more efficiently.

