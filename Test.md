**cancel_order_by_id 📍**

```python
def cancel_order_by_id(self, order_id: str, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def cancel_order_by_id(self, order_id: str, market: str, params: (dict, NoneType) = None) -> dict:
        """
        [Doc]
        Cancel an order by giving its id
        [Params]
        :param order_id: order id as a string
        :param market: example "BTC/USD"
        :param params: additional parameters
        [Returns]
        :return: the order as a dict as provided by CCXT
        """

        if params is None:
            params = {}
        return self.client.cancel_order(order_id, market, params=params)

```



</details>


**Documentation 🔍️**

*Cancel an order by giving its id*  

**Parameters ⚙️**

- order_id  
*order id as a string*  
- market  
*example "BTC/USD"*  
- params  
*additional parameters*  

**Returns ✉️**

*the order as a dict as provided by CCXT*  



# 
