An [API key](https://ncbiinsights.ncbi.nlm.nih.gov/2017/11/02/new-api-keys-for-the-e-utilities/)
can be passed to any of the functions as an argument (for example,
`equery(..., api_key='ABCD123')`), or it can be initialized at the module level
with:

```python
import entrez
entrez.API_KEY = 'ABCD123'
```

and from that point on, all the queries will have the API key automatically
incorporated.