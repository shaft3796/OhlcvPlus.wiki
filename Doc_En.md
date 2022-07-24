---

### 📌 WrappedGenericExchange 

This class is the main class of EZXT lib, it is used to wrap any exchange in CCXT.
    
####  __init__ 📍

```python
def __init__(self, exchange):
```

<details>
<summary>code</summary>

```python
    def __init__(self, exchange):
        """
        [Doc]
        Constructor of WrappedGenericExchange class
        [Params]
        :param exchange: a ccxt exchange ( a class not an object ), e. g. ccxt.huobi
        """
        # check if there is a custom class for the exchange
        name = exchange.__name__.lower()
        if name in customs and self.__class__.__name__ == WrappedGenericExchange.__name__:
            print(f"{Colors.YELLOW} Warning {name} has a custom class provided by EZXT, please use {customs[name]} "
                  f"class instead of WrappedGenericExchange if you don't want to encouter some unexpected issues")

        self.exchange = exchange  # Look at the method docstring
        self.client = exchange({'enableRateLimit': True})  # Store the instanced client
        self.ClientState = ClientState.NOT_AUTHENTICATED  # Store the client state

```



</details>


#####  Documentation 🔍️

*Constructor of WrappedGenericExchange class*  
#####  Parameters ⚙️

- exchange  
*a ccxt exchange ( a class not an object ), e. g. ccxt.huobi*  



# 


####  authenticate_client 📍

```python
def authenticate_client(self, api_key: str, api_secret: str, enable_rate_limit: bool = True):
```

<details>
<summary>code</summary>

```python
    @only_implemented_types
    def authenticate_client(self, api_key: str, api_secret: str,
                            enable_rate_limit: bool = True):
        """
        [Doc]
        Authenticate your client to acces private API
        [Params]
        :param api_key: api key in your exchange settings
        :param api_secret: api secret in your exchange settings
        :param enable_rate_limit: True to activate the control of the ratelimit
        """

        self.client = self.exchange({
            'apiKey': api_key,
            'secret': api_secret,
            'enableRateLimit': enable_rate_limit
        })
        self.ClientState = ClientState.AUTHENTICATED

```



</details>


#####  Documentation 🔍️

*Authenticate your client to acces private API*  
#####  Parameters ⚙️

- api_key  
*api key in your exchange settings*  
- api_secret  
*api secret in your exchange settings*  
- enable_rate_limit  
*True to activate the control of the ratelimit*  



# 


####  cancel_order_by_id 📍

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


#####  Documentation 🔍️

*Cancel an order by giving its id*  
#####  Parameters ⚙️

- order_id  
*order id as a string*  
- market  
*example "BTC/USD"*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  



# 


####  cancel_order_by_object 📍

```python
def cancel_order_by_object(self, order: dict, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def cancel_order_by_object(self, order: dict, market: str, params: (dict, NoneType) = None) -> dict:
        """
        [Doc]
        Cancel an order by giving the dict returned by get_order() or any methods used to post an order
        [Params]
        :param order: order as a dict as provided by CCXT or EZXT get_order method
        :param market: example "BTC/USD"
        :param params: additional parameters
        [Returns]
        :return: the order as a dict as provided by CCXT
        """

        if params is None:
            params = {}
        return self.client.cancel_order(order["info"]["id"], market, params=params)

```



</details>


#####  Documentation 🔍️

*Cancel an order by giving the dict returned by get_order() or any methods used to post an order*  
#####  Parameters ⚙️

- order  
*order as a dict as provided by CCXT or EZXT get_order method*  
- market  
*example "BTC/USD"*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  



# 


####  get_all_open_orders 📍

```python
def get_all_open_orders(self, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> list:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_all_open_orders(self, market: str, params: (dict, NoneType) = None) -> list:
        """
        [Doc]
        Return all open orders of a specific market or not
        [Params]
        :param market: example "BTC/USD"
        :param params: additional parameters
        [Returns]
        :return: orders as list of dict as provided by CCXT
        """
        if params is None:
            params = {}
        return self.client.fetch_open_orders(symbol=market, params=params)

```



</details>


#####  Documentation 🔍️

*Return all open orders of a specific market or not*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- params  
*additional parameters*  

#####  Returns ✉️

*orders as list of dict as provided by CCXT*  



# 


####  get_all_orders 📍

```python
def get_all_orders(self, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> list:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_all_orders(self, market: str, params: (dict, NoneType) = None) -> list:
        """
        [Doc]
        Return all orders of a specific market or not
        [Params]
        :param market: example "BTC/USD"
        :param params: additional parameters
        [Returns]
        :return: orders as list of dict as provided by CCXT
        """
        if params is None:
            params = {}
        return self.client.fetch_orders(symbol=market, params=params)

```



</details>


#####  Documentation 🔍️

*Return all orders of a specific market or not*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- params  
*additional parameters*  

#####  Returns ✉️

*orders as list of dict as provided by CCXT*  



# 


####  get_ask 📍

```python
def get_ask(self, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> (<class 'int'>, <class 'float'>):
```

<details>
<summary>code</summary>

```python
    @load_markets
    @only_implemented_types
    def get_ask(self, market: str, params: (dict, NoneType) = None) -> (int, float):
        """
        [Doc]
        Return ask price of a market
        [Params]
        :param market: example: "BTC/USD"
        :param params: additional parameters
        [Returns]
        :return: ask price
        """
        if params is None:
            params = {}
        return int(self.client.fetch_ticker(market, params=params)["ask"])

```



</details>


#####  Documentation 🔍️

*Return ask price of a market*  
#####  Parameters ⚙️

- market  
*example*  
- params  
*additional parameters*  

#####  Returns ✉️

*ask price*  



# 


####  get_balance 📍

```python
def get_balance(self, token: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> float:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @load_markets
    @only_implemented_types
    def get_balance(self, token: str, params: (dict, NoneType) = None) -> float:
        """
        [Doc]
        Return total balance of an asset
        [Params]
        :param token: example: 'BTC'
        :param params: additional parameters
        [Returns]
        :return: total balance
        """
        if params is None:
            params = {}
        balances = self.client.fetch_balance(params=params)
        balance = balances.get(token, {})
        total = balance.get('total', 0)
        return float(total)

```



</details>


#####  Documentation 🔍️

*Return total balance of an asset*  
#####  Parameters ⚙️

- token  
*example*  
- params  
*additional parameters*  

#####  Returns ✉️

*total balance*  



# 


####  get_bid 📍

```python
def get_bid(self, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> (<class 'int'>, <class 'float'>):
```

<details>
<summary>code</summary>

```python
    @load_markets
    @only_implemented_types
    def get_bid(self, market: str, params: (dict, NoneType) = None) -> (int, float):
        """
        [Doc]
        Return bid price of a market
        [Params]
        :param market: Example: "BTC/USD"
        :param params: Additional parameters
        [Returns]
        :return: bid price
        """
        if params is None:
            params = {}
        return int(self.client.fetch_ticker(market, params=params)["bid"])

```



</details>


#####  Documentation 🔍️

*Return bid price of a market*  
#####  Parameters ⚙️

- market  
*Example*  
- params  
*Additional parameters*  

#####  Returns ✉️

*bid price*  



# 


####  get_free_balance 📍

```python
def get_free_balance(self, token: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> float:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @load_markets
    @only_implemented_types
    def get_free_balance(self, token: str, params: (dict, NoneType) = None) -> float:
        """
        [Doc]
        Return available balance of an asset
        [Params]
        :param token: example: 'BTC'
        :param params: additional parameters
        [Return]
        :return: available balance
        """
        if params is None:
            params = {}
        balances = self.client.fetch_balance(params=params)
        balance = balances.get(token, {})
        free = balance.get('free', 0)
        return float(free)

```



</details>


#####  Documentation 🔍️

*Return available balance of an asset*  
#####  Parameters ⚙️

- token  
*example*  
- params  
*additional parameters*  
*[Return]*  
*:return: available balance*  



# 


####  get_kline 📍

```python
def get_kline(self, market: str, timeframe: str, since: (<class 'str'>, <class 'int'>, <class 'NoneType'>), limit: (<class 'int'>, <class 'NoneType'>), params: (<class 'dict'>, <class 'NoneType'>) = None) -> pandas.core.frame.DataFrame:
```

<details>
<summary>code</summary>

```python
    @only_implemented_types
    def get_kline(self, market: str, timeframe: str, since: (str, int, NoneType), limit: (int, NoneType),
                  params: (dict, NoneType) = None) -> pd.DataFrame:
        """
        [Doc]
        Download kline for a market
        [Params]
        :param market: example "ETH/USD"
        :param timeframe: usually '1y', '1m', '1d', '1w', '1h'...
        :param since: timestamp of the first candle to download
        :param limit: number of candles to download limited by the exchange
        :param params: additional parameters
        [Returns]
        :return: a pandas dataframe
        """
        if params is None:
            params = {}
        kline = self.client.fetch_ohlcv(market, timeframe, since=since, limit=limit, params=params)
        dataframe = pd.DataFrame(kline)
        if dataframe.empty:
            return dataframe
        dataframe.rename(columns={0: 'timestamp', 1: 'open', 2: 'high', 3: 'low', 4: 'close', 5: 'volume'},
                         inplace=True)
        return dataframe

```



</details>


#####  Documentation 🔍️

*Download kline for a market*  
#####  Parameters ⚙️

- market  
*example "ETH/USD"*  
- timeframe  
*usually '1y', '1m', '1d', '1w', '1h'...*  
- since  
*timestamp of the first candle to download*  
- limit  
*number of candles to download limited by the exchange*  
- params  
*additional parameters*  

#####  Returns ✉️

*a pandas dataframe*  



# 


####  get_market 📍

```python
def get_market(self, market: str) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_implemented_types
    def get_market(self, market: str) -> dict:
        """
        [Doc]
        Return some market informations
        [Params]
        :param market: example "ETH/USD"
        [Returns]
        :return: a dict containing market informations ( use the method do see the response )
        """
        return self.client.market(market)

```



</details>


#####  Documentation 🔍️

*Return some market informations*  
#####  Parameters ⚙️

- market  
*example "ETH/USD"*  

#####  Returns ✉️

*a dict containing market informations ( use the method do see the response )*  



# 


####  get_order 📍

```python
def get_order(self, order_id: str, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_order(self, order_id: str, market: str, params: (dict, NoneType) = None) -> dict:
        """
        [Doc]
        Get an order as a dict
        [Params]
        :param order_id: order id
        :param market: market example "ETH/USD"
        :param params: additional parameters
        [Returns]
        :return: the order as a dict as provided by CCXT
        """
        if params is None:
            params = {}
        return self.client.fetch_order(order_id, market, params=params)

```



</details>


#####  Documentation 🔍️

*Get an order as a dict*  
#####  Parameters ⚙️

- order_id  
*order id*  
- market  
*market example "ETH/USD"*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  



# 


####  get_order_size 📍

```python
def get_order_size(self, market: str, side: str, size_type: str, size: (<class 'float'>, <class 'int'>), price: (<class 'float'>, <class 'int'>, <class 'NoneType'>) = None, params: (<class 'dict'>, <class 'NoneType'>) = None) -> float:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_order_size(self, market: str, side: str, size_type: str, size: (float, int), price: (float, int, NoneType)
    = None, params: (dict, NoneType) = None) -> float:
        """
        [Doc]
        This method is used to properly get the value to fill the size parameter to post an order, please be focused
        when you read parameters description
        [Params]
        :param market: example "BTC/USD"
        :param side: "buy" or "sell"
        :param size_type:
        'currency_1_amount': size is in currency 1, for the market "BTC/USD", you have to fill the size with the amount
        in BTC you want to buy/sell
        'currency_2_amount': size is in currency 2, for the market "BTC/USD", you have to fill the size with the amount
        in USD you want to buy/sell
        'currency_1_percent': size in percent of your available balance, for the market "BTC/USD", if you have 1 BTC and
         you want to sell 0.5 BTC for example, you will have to fill size parameter with 50 (50% of your 1 BTC)
        'currency_2_percent': size in percent of your available balance, for the market "BTC/USD", if you have 6 USD and
         you want to buy for 3 USD for example, you will have to fill size parameter with 50 (50% of your 6 USD)
        :param size: the value you have to fill depend on the size_type
        :param price: If you don't fill this parameter, the method will get the market price.
        :param params: additional parameters
        [Returns]
        :return: the size of your order
        """

        if params is None:
            params = {}
        currency_1_name, currency_2_name = market.split("/")

        # Getting the price
        if price is None:
            if side == "buy":
                price = self.client.fetch_ticker(market)["bid"]
            else:
                price = self.client.fetch_ticker(market)["ask"]

        # Parsing size_type & size
        if size_type == "currency_2_amount":
            size = size / price
        elif size_type == "currency_2_percent":
            balance = self.get_free_balance(currency_2_name, params=params)  # Getting the balance
            size = size / 100 * balance
            size = size / price
        elif size_type == "currency_1_percent":
            balance = self.get_free_balance(currency_1_name, params=params)  # Getting the balance
            size = size / 100 * balance
        elif size_type == "currency_1_amount":
            pass  # Nothing to do
        else:
            raise WrongSizeType

        size = float(size)

        # Parsing size with market minimum order size
        precision, minimum = self.get_precision(market)
        # precision of the market ( number of digits after the decimal point)
        digits = int(math.sqrt((int(math.log10(precision)) + 1) ** 2)) + 1
        # Apply the precision
        size = truncate(size, digits)
        # Apply the minimum
        if size < minimum:
            return 0

        return size

```



</details>


#####  Documentation 🔍️

*This method is used to properly get the value to fill the size parameter to post an order, please be focused*  
*when you read parameters description*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- side  
*"buy" or "sell"*  
- size_type  




*'currency_1_amount': size is in currency 1, for the market "BTC/USD", you have to fill the size with the amount*  
*in BTC you want to buy/sell*  
*'currency_2_amount': size is in currency 2, for the market "BTC/USD", you have to fill the size with the amount*  
*in USD you want to buy/sell*  
*'currency_1_percent': size in percent of your available balance, for the market "BTC/USD", if you have 1 BTC and*  
*you want to sell 0.5 BTC for example, you will have to fill size parameter with 50 (50% of your 1 BTC)*  
*'currency_2_percent': size in percent of your available balance, for the market "BTC/USD", if you have 6 USD and*  
*you want to buy for 3 USD for example, you will have to fill size parameter with 50 (50% of your 6 USD)*  
- size  
*the value you have to fill depend on the size_type*  
- price  
*If you don't fill this parameter, the method will get the market price.*  
- params  
*additional parameters*  

#####  Returns ✉️

*the size of your order*  



# 


####  get_order_status_by_id 📍

```python
def get_order_status_by_id(self, order_id: str, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> str:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_order_status_by_id(self, order_id: str, market: str, params: (dict, NoneType) = None) -> str:
        """
        [Doc]
        Get the status of an order by giving its id
        [Params]
        :param order_id: order id as a string
        :param market: example "BTC/USD"
        :param params: additional parameters
        [Params]
        :return: the status of the order as provided by CCXT
        """

        if params is None:
            params = {}
        order = self.get_order(order_id, market, params=params)

        return order["info"]["status"]

```



</details>


#####  Documentation 🔍️

*Get the status of an order by giving its id*  
#####  Parameters ⚙️

- order_id  
*order id as a string*  
- market  
*example "BTC/USD"*  
- params  
*additional parameters*  
*:return: the status of the order as provided by CCXT*  



# 


####  get_order_status_by_object 📍

```python
def get_order_status_by_object(self, order: dict) -> str:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_order_status_by_object(self, order: dict) -> str:
        """
        [Doc]
        Get the status of an order by giving the dict returned by get_order() or any methods used to post an order
        [Params]
        :param order: order as a dict as provided by CCXT
        [Returns]
        :return: the status of the order as provided by CCXT
        """

        return order["info"]["status"]

```



</details>


#####  Documentation 🔍️

*Get the status of an order by giving the dict returned by get_order() or any methods used to post an order*  
#####  Parameters ⚙️

- order  
*order as a dict as provided by CCXT*  

#####  Returns ✉️

*the status of the order as provided by CCXT*  



# 


####  get_precision 📍

```python
def get_precision(self, market: str) -> tuple[float, float]:
```

<details>
<summary>code</summary>

```python
    @only_implemented_types
    def get_precision(self, market: str) -> tuple[float, float]:
        """
        [Doc]
        Get the precision of a market and minimal order size
        [Params]
        :param market: example "ETH/USD"
        [Returns]
        :return: (market precision, minimal size)
        """
        market = self.get_market(market)
        return float(market["precision"]["amount"]), float(market["limits"]["amount"]["min"])

```



</details>


#####  Documentation 🔍️

*Get the precision of a market and minimal order size*  
#####  Parameters ⚙️

- market  
*example "ETH/USD"*  

#####  Returns ✉️

*(market precision, minimal size)*  



# 


####  load_ohlcv 📍

```python
def load_ohlcv(self, market: str, timeframe: str, since: int, limit: int, output: bool = True, download_size: int = 100, path: (<class 'str'>, <class 'NoneType'>) = 'data/') -> pandas.core.frame.DataFrame:
```

<details>
<summary>code</summary>

```python
    @only_implemented_types
    def load_ohlcv(self, market: str, timeframe: str, since: int, limit: int, output: bool = True,
                   download_size: int = 100, path: (str, NoneType) = "data/") -> pd.DataFrame:
        """
        [Doc]
        Load ohlcv method work as the get_kline method with some more features:
        you can very quickly download a lot of candles using multithreading with just one call.
        you can save your data as a csv file to be able to load it from a file when you need it to gain a lot of speed.
        you can pass -1 wich indirectely mean "now" as the limit to update your data everytime you load it with
        the last candles, the method just download candles you don't have.
        [Params]
        :param market: example "BTC/USD".
        :param timeframe: usually '1y', '1m', '1d', '1w', '1h'...
        :param since: timestamp of the first candle to download.
        :param limit: number of candles you want to download, use -1 to download as many candles as possible and to
        update your dataframe with the last candles if you chose to save your data to the filesystem.
        :param output: Display download and load informations, nottably the progress bar.
        :param download_size: number of requests sheduled at the same time, increase this parameter may cause some
        issues ! Decrease this parameter will make the download slower but you can do it if you encounter some issues.
        :param path: None will disable the data saving to the file system and everytime you call this method,
        data will be downloaded. If you pass a path as a string to this parameter or let the default value, data will
        be saved to this path as csv files and the method will check to this path if a file exists with data you want
        to load.
        [Returns]
        :return: a pandas dataframe indexed from 0 to your number of candles minus one with these columns :
        'timestamp' | 'open' | 'high' | 'low' | 'close' | 'volume'
        """

        # mkdir if path doesn't exist
        if path is not None:
            if not os.path.exists(path):
                os.mkdir(path)

        def append(df):
            """
            This method update a dataframe with new candles
            """
            print(f"{Colors.PURPLE} EZXT is updating your data with new candles {Colors.END}")
            # time between 2 rows + last timestamp
            _since = int(df.iloc[1]["timestamp"] - df.iloc[0]["timestamp"] + df.iloc[-1]["timestamp"])
            _limit = int((time.time() * 1000 - _since) / 60000 + 100)
            _df = self.__download__(market, timeframe, _since, _limit, output=output, download_size=download_size)
            df = pd.concat([df, _df], ignore_index=True)
            return df

        # Check if user want to enable file system
        if path is None:
            # Case 1 - saving to file system disable
            if limit == -1:  # We download in this case as many candles as possible
                now = time.time() * 1000
                limit = int(
                    (now - since) / 60 + 100)  # We could have set here a super high number for the limit parameter
                # but we are doing it here in a cleaner way

            return self.__download__(market, timeframe, since, limit, output, download_size)

            pass
        else:
            # File system enabled, check if our data was already saved in a file
            filename = self.__get_file_name__(market, timeframe, since, limit)
            fullpath = path + filename
            if os.path.exists(fullpath):
                # Case 2 - File system enable, data was already downloaded, we load it
                dataframe = pd.read_csv(fullpath, index_col=0)
                # Check if we have to update the dataframe
                if limit == -1:
                    dataframe = append(dataframe)
                    # We save the new dataframe
                    dataframe.to_csv(path + filename)

                return dataframe
            else:
                # Case 3 - We download & save market data
                filename = self.__get_file_name__(market, timeframe, since, limit)
                if limit == -1:  # We download in this case as many candles as possible
                    limit = int((time.time() * 1000 - since) / 60000 + 100)
                dataframe = self.__download__(market, timeframe, since, limit, output, download_size)
                # We save the new dataframe
                dataframe.to_csv(path + filename)

                return dataframe

```



</details>


#####  Documentation 🔍️

*Load ohlcv method work as the get_kline method with some more features:*  
*you can very quickly download a lot of candles using multithreading with just one call.*  
*you can save your data as a csv file to be able to load it from a file when you need it to gain a lot of speed.*  
*you can pass -1 wich indirectely mean "now" as the limit to update your data everytime you load it with*  
*the last candles, the method just download candles you don't have.*  
#####  Parameters ⚙️

- market  
*example "BTC/USD".*  
- timeframe  
*usually '1y', '1m', '1d', '1w', '1h'...*  
- since  
*timestamp of the first candle to download.*  
- limit  
*number of candles you want to download, use -1 to download as many candles as possible and to*  
*update your dataframe with the last candles if you chose to save your data to the filesystem.*  
- output  
*Display download and load informations, nottably the progress bar.*  
- download_size  
*number of requests sheduled at the same time, increase this parameter may cause some*  
*issues ! Decrease this parameter will make the download slower but you can do it if you encounter some issues.*  
- path  
*None will disable the data saving to the file system and everytime you call this method,*  
*data will be downloaded. If you pass a path as a string to this parameter or let the default value, data will*  
*be saved to this path as csv files and the method will check to this path if a file exists with data you want*  
*to load.*  

#####  Returns ✉️

*a pandas dataframe indexed from 0 to your number of candles minus one with these columns :*  
*'timestamp' | 'open' | 'high' | 'low' | 'close' | 'volume'*  



# 


####  post_limit_order 📍

```python
def post_limit_order(self, market: str, side: str, size: (<class 'float'>, <class 'int'>), price: (<class 'float'>, <class 'int'>), params: (<class 'dict'>, <class 'NoneType'>) = None) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def post_limit_order(self, market: str, side: str, size: (float, int), price: (float, int),
                         params: (dict, NoneType) = None) -> dict:
        """
        [Doc]
        Post a limit order
        [Params]
        :param market: example "BTC/USD"
        :param side: "buy" or "sell"
        :param size: the size of the order, it's recommended to use get_order_size method
        :param price: trigger price of the order
        :param params: additional parameters
        [Returns]
        :return: the order as a dict as provided by CCXT
        """

        if params is None:
            params = {}
        if size <= 0:
            return {}

        return self.client.create_order(symbol=market, type="limit", side=side, amount=size, price=price,
                                        params=params)

```



</details>


#####  Documentation 🔍️

*Post a limit order*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- side  
*"buy" or "sell"*  
- size  
*the size of the order, it's recommended to use get_order_size method*  
- price  
*trigger price of the order*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  



# 


####  post_market_order 📍

```python
def post_market_order(self, market: str, side: str, size: (<class 'float'>, <class 'int'>), params: (<class 'dict'>, <class 'NoneType'>) = None) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def post_market_order(self, market: str, side: str, size: (float, int), params: (dict, NoneType) = None) -> dict:
        """
        [Doc]
        Post a market order
        [Params]
        :param market: example "BTC/USD"
        :param side: "buy" or "sell"
        :param size: the size of the order, it's recommended to use get_order_size method
        :param params: additional parameters
        [Returns]
        :return: the order as a dict as provided by CCXT
        """

        if params is None:
            params = {}
        if size <= 0:
            return {}

        return self.client.create_order(symbol=market, type="market", side=side, amount=size, params=params)

```



</details>


#####  Documentation 🔍️

*Post a market order*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- side  
*"buy" or "sell"*  
- size  
*the size of the order, it's recommended to use get_order_size method*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  



# 


####  post_stop_loss_order 📍

```python
def post_stop_loss_order(self, market: str, side: str, size: (<class 'float'>, <class 'int'>), price: (<class 'float'>, <class 'int'>), params: (<class 'dict'>, <class 'NoneType'>) = None) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def post_stop_loss_order(self, market: str, side: str, size: (float, int), price: (float, int),
                             params: (dict, NoneType) = None) -> dict:
        """
        [Doc]
        Post a stop order
        [Params]
        :param market: example "BTC/USD"
        :param side: "buy" or "sell"
        :param size: the size of the order, it's recommended to use get_order_size method
        :param price: trigger price of the order
        :param params: additional parameters
        [Returns]
        :return: the order as a dict as provided by CCXT
        """

        if params is None:
            params = {}
        if size <= 0:
            return {}

        params.update({"stopPrice": price})

        return self.client.create_order(symbol=market, type="stop", side=side, amount=size, price=price,
                                        params=params)

```



</details>


#####  Documentation 🔍️

*Post a stop order*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- side  
*"buy" or "sell"*  
- size  
*the size of the order, it's recommended to use get_order_size method*  
- price  
*trigger price of the order*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  



# 


####  post_take_profit_order 📍

```python
def post_take_profit_order(self, market: str, side: str, size: (<class 'float'>, <class 'int'>), price: (<class 'float'>, <class 'int'>), params: (<class 'dict'>, <class 'NoneType'>) = None) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def post_take_profit_order(self, market: str, side: str, size: (float, int), price: (float, int),
                               params: (dict, NoneType) = None) -> dict:
        """
        [Doc]
        Post a tp order
        [Params]
        :param market: example "BTC/USD"
        :param side: "buy" or "sell"
        :param size: the size of the order, it's recommended to use get_order_size method
        :param price: trigger price of the order
        :param params: additional parameters
        [Returns]
        :return: the order as a dict as provided by CCXT
        """

        if params is None:
            params = {}
        if size <= 0:
            return {}

        params.update({"triggerPrice": price})

        return self.client.create_order(symbol=market, type='takeProfit', side=side, amount=size,
                                        params=params)

```



</details>


#####  Documentation 🔍️

*Post a tp order*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- side  
*"buy" or "sell"*  
- size  
*the size of the order, it's recommended to use get_order_size method*  
- price  
*trigger price of the order*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  


---

### 📌 WrappedFtxClient 


####  __init__ 📍

```python
def __init__(self):
```

<details>
<summary>code</summary>

```python
    def __init__(self):
        """
        [Doc]
        Instantiate an ftx ccxt client
        """
        super().__init__(ccxt.ftx)

```



</details>


#####  Documentation 🔍️

*Instantiate an ftx ccxt client*  



# 


####  authenticate_client 📍

```python
def authenticate_client(self, api_key: str, api_secret: str, enable_rate_limit: bool = True, subaccount_name: (<class 'str'>, <class 'NoneType'>) = None):
```

<details>
<summary>code</summary>

```python
    @only_implemented_types
    def authenticate_client(self, api_key: str, api_secret: str,
                            enable_rate_limit: bool = True, subaccount_name: (str, NoneType) = None):
        """
        [Doc]
        Authenticate a FTX ccxt client
        [Params]
        :param api_key: api key in your cex settings
        :param api_secret: api secret in your cex settings
        :param enable_rate_limit: True to activate the control of the ratelimit
        :param subaccount_name: the name of the subaccount you want to use
        """

        self.client = self.exchange({
            'apiKey': api_key,
            'secret': api_secret,
            'enableRateLimit': enable_rate_limit,
            'headers': {'FTX-SUBACCOUNT': subaccount_name}
        })
        self.ClientState = ClientState.AUTHENTICATED
        # Adding an implicit method to get account data
        self.client.define_rest_api({}, "private_get_account", ['/account'])

```



</details>


#####  Documentation 🔍️

*Authenticate a FTX ccxt client*  
#####  Parameters ⚙️

- api_key  
*api key in your cex settings*  
- api_secret  
*api secret in your cex settings*  
- enable_rate_limit  
*True to activate the control of the ratelimit*  
- subaccount_name  
*the name of the subaccount you want to use*  



# 


####  cancel_order_by_id 📍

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
        Cancel an FTX order by giving its id
        [Params]
        :param order_id: order id as a string
        :param market: example "BTC/USD"
        :param params: additional parameters
        [Returns]
        :return: the order as a dict as provided by CCXT
        """
        if params is None:
            params = {}
        order = self.get_order(order_id, market)
        order_type = order['info']['type']
        if order_type == "stop" or order_type == "take_profit":
            params.update({'method': 'privateDeleteConditionalOrdersOrderId'})
        else:
            params.update({'method': 'privateDeleteOrdersOrderId'})

        return self.client.cancel_order(order_id, market, params=params)

```



</details>


#####  Documentation 🔍️

*Cancel an FTX order by giving its id*  
#####  Parameters ⚙️

- order_id  
*order id as a string*  
- market  
*example "BTC/USD"*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  



# 


####  cancel_order_by_object 📍

```python
def cancel_order_by_object(self, order: dict, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def cancel_order_by_object(self, order: dict, market: str, params: (dict, NoneType) = None) -> dict:
        """
        [Doc]
        Cancel an FTX order by giving the dict returned by get_order() or any methods used to post an order
        [Params]
        :param order: order as a dict as provided by CCXT or EZXT get_order method
        :param market: example "BTC/USD"
        :param params: additional parameters
        [Returns]
        :return: the order as a dict as provided by CCXT
        """
        if params is None:
            params = {}
        order_type = order['info']['type']
        if order_type == "stop" or order_type == "take_profit":
            params.update({'method': 'privateDeleteConditionalOrdersOrderId'})
        else:
            params.update({'method': 'privateDeleteOrdersOrderId'})

        return self.client.cancel_order(order["info"]["id"], market, params=params)

```



</details>


#####  Documentation 🔍️

*Cancel an FTX order by giving the dict returned by get_order() or any methods used to post an order*  
#####  Parameters ⚙️

- order  
*order as a dict as provided by CCXT or EZXT get_order method*  
- market  
*example "BTC/USD"*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  



# 


####  close_future_position 📍

```python
def close_future_position(self, market: str, limit_price: (<class 'int'>, <class 'float'>, <class 'NoneType'>) = None):
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def close_future_position(self, market: str, limit_price: (int, float, NoneType) = None):
        """
        [Doc]
        Completly close any open position in a future market of FTX
        [Params]
        :param market: future market, ( e.g "BTC-PERP" )
        :param limit_price: If you want to close your position with a limit order, fill this parameter with limit price
        """

        position = self.get_position(market)
        if limit_price is not None:
            self.post_limit_order(market, "buy" if position["side"] == "sell" else "sell", float(position['size']),
                                  limit_price, params={"reduceOnly": True})
        else:
            self.post_market_order(market, "buy" if position["side"] == "sell" else "sell", float(position['size']),
                                   params={"reduceOnly": True})

```



</details>


#####  Documentation 🔍️

*Completly close any open position in a future market of FTX*  
#####  Parameters ⚙️

- market  
*future market, ( e.g "BTC-PERP" )*  
- limit_price  
*If you want to close your position with a limit order, fill this parameter with limit price*  



# 


####  get_account_data 📍

```python
def get_account_data(self) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_account_data(self) -> dict:
        """
        [Doc]
        Recover some account informations on FTX
        [Returns]
        :return: a dict with the following keys: AccountIdentifier, collateral, totalAccountValue
        """
        response = self.client.private_get_account()['result']
        data = {'accountIdentifier': response['accountIdentifier'],
                'collateral': response['collateral'],
                'totalAccountValue': response['totalAccountValue']}

        return data

```



</details>


#####  Documentation 🔍️

*Recover some account informations on FTX*  

#####  Returns ✉️

*a dict with the following keys: AccountIdentifier, collateral, totalAccountValue*  



# 


####  get_all_open_orders 📍

```python
def get_all_open_orders(self, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> list:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_all_open_orders(self, market: str, params: (dict, NoneType) = None) -> list:
        """
        [Doc]
        Return all open orders of a specific market or not
        [Params]
        :param market: example "BTC/USD"
        :param params: additional parameters
        [Returns]
        :return: orders as list of dict as provided by CCXT
        """
        if params is None:
            params = {}
        return self.client.fetch_open_orders(symbol=market, params=params)

```



</details>


#####  Documentation 🔍️

*Return all open orders of a specific market or not*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- params  
*additional parameters*  

#####  Returns ✉️

*orders as list of dict as provided by CCXT*  



# 


####  get_all_orders 📍

```python
def get_all_orders(self, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> list:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_all_orders(self, market: str, params: (dict, NoneType) = None) -> list:
        """
        [Doc]
        Return all orders of a specific market or not
        [Params]
        :param market: example "BTC/USD"
        :param params: additional parameters
        [Returns]
        :return: orders as list of dict as provided by CCXT
        """
        if params is None:
            params = {}
        return self.client.fetch_orders(symbol=market, params=params)

```



</details>


#####  Documentation 🔍️

*Return all orders of a specific market or not*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- params  
*additional parameters*  

#####  Returns ✉️

*orders as list of dict as provided by CCXT*  



# 


####  get_ask 📍

```python
def get_ask(self, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> (<class 'int'>, <class 'float'>):
```

<details>
<summary>code</summary>

```python
    @load_markets
    @only_implemented_types
    def get_ask(self, market: str, params: (dict, NoneType) = None) -> (int, float):
        """
        [Doc]
        Return ask price of a market
        [Params]
        :param market: example: "BTC/USD"
        :param params: additional parameters
        [Returns]
        :return: ask price
        """
        if params is None:
            params = {}
        return int(self.client.fetch_ticker(market, params=params)["ask"])

```



</details>


#####  Documentation 🔍️

*Return ask price of a market*  
#####  Parameters ⚙️

- market  
*example*  
- params  
*additional parameters*  

#####  Returns ✉️

*ask price*  



# 


####  get_balance 📍

```python
def get_balance(self, token: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> float:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @load_markets
    @only_implemented_types
    def get_balance(self, token: str, params: (dict, NoneType) = None) -> float:
        """
        [Doc]
        Return total balance of an asset
        [Params]
        :param token: example: 'BTC'
        :param params: additional parameters
        [Returns]
        :return: total balance
        """
        if params is None:
            params = {}
        balances = self.client.fetch_balance(params=params)
        balance = balances.get(token, {})
        total = balance.get('total', 0)
        return float(total)

```



</details>


#####  Documentation 🔍️

*Return total balance of an asset*  
#####  Parameters ⚙️

- token  
*example*  
- params  
*additional parameters*  

#####  Returns ✉️

*total balance*  



# 


####  get_bid 📍

```python
def get_bid(self, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> (<class 'int'>, <class 'float'>):
```

<details>
<summary>code</summary>

```python
    @load_markets
    @only_implemented_types
    def get_bid(self, market: str, params: (dict, NoneType) = None) -> (int, float):
        """
        [Doc]
        Return bid price of a market
        [Params]
        :param market: Example: "BTC/USD"
        :param params: Additional parameters
        [Returns]
        :return: bid price
        """
        if params is None:
            params = {}
        return int(self.client.fetch_ticker(market, params=params)["bid"])

```



</details>


#####  Documentation 🔍️

*Return bid price of a market*  
#####  Parameters ⚙️

- market  
*Example*  
- params  
*Additional parameters*  

#####  Returns ✉️

*bid price*  



# 


####  get_free_balance 📍

```python
def get_free_balance(self, token: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> float:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @load_markets
    @only_implemented_types
    def get_free_balance(self, token: str, params: (dict, NoneType) = None) -> float:
        """
        [Doc]
        Return available balance of an asset
        [Params]
        :param token: example: 'BTC'
        :param params: additional parameters
        [Return]
        :return: available balance
        """
        if params is None:
            params = {}
        balances = self.client.fetch_balance(params=params)
        balance = balances.get(token, {})
        free = balance.get('free', 0)
        return float(free)

```



</details>


#####  Documentation 🔍️

*Return available balance of an asset*  
#####  Parameters ⚙️

- token  
*example*  
- params  
*additional parameters*  
*[Return]*  
*:return: available balance*  



# 


####  get_future_order_size 📍

```python
def get_future_order_size(self, market: str, side: str, size_type: str, size: (<class 'float'>, <class 'int'>), price: (<class 'float'>, <class 'int'>, <class 'NoneType'>) = None, params: (<class 'dict'>, <class 'NoneType'>) = None) -> float:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_future_order_size(self, market: str, side: str, size_type: str, size: (float, int),
                              price: (float, int, NoneType)
                              = None, params: (dict, NoneType) = None) -> float:
        """
        [Doc]
        This method is used to properly get the value to fill the size parameter to post an order on FTX future
        markets
        [Params]
        :param market: example "BTC-PERP"
        :param side: "buy" or "sell"
        :param size_type:
        currency_1_amount:
        size is in currency 1, for the market "BTC-PERP", you have to fill the size with the amount in BTC you want
        to buy/sell
        currency_2_amount: size is in currency 2, for the market "BTC-PERP", you have to fill the size
        with the amount in USD you want to buy/sell
        currency_1_percent: size in percent of your available balance,
        for the market "BTC-PERP", if you have 1 BTC and you want to sell 0.5 BTC for example, you will have to fill
        size parameter with 50 (50% of your 1 BTC)
        currency_2_percent: size in percent of your available balance,
        for the market "BTC-PERP", if you have 6 USD and you want to buy for 3 USD for example, you will have to fill
        size parameter with 50 (50% of your 6 USD)
        leverage: size in leverage of your account (e.g 2 is two time your collateral )
        :param size: the value you have to fill depend on the size_type
        :param price: If you don't fill this parameter, the method will get the market price.
        :param params:
        additional parameters
        [Returns]
        :return: the size of your order
        """

        if params is None:
            params = {}
        currency_1_name, currency_2_name = market.split("-")[0], "USD"

        # Getting the price
        if price is None:
            if side == "buy":
                price = self.client.fetch_ticker(market)["bid"]
            else:
                price = self.client.fetch_ticker(market)["ask"]

        # Parsing size_type & size
        if size_type == "currency_2_amount":
            size = size / price
        elif size_type == "currency_2_percent":
            balance = self.get_free_balance(currency_2_name, params=params)  # Getting the balance
            size = size / 100 * balance
            size = size / price
        elif size_type == "currency_1_percent":
            balance = self.get_free_balance(currency_1_name, params=params)  # Getting the balance
            size = size / 100 * balance
        elif size_type == "currency_1_amount":
            pass  # Nothing to do
        elif size_type == "leverage":
            usd_size = self.get_total_collateral()
            price = self.get_bid(market)
            size = usd_size * size / price  # Here size represent the leverage
        else:
            raise WrongSizeType

        size = float(size)

        # Parsing size with market minimum order size
        precision, minimum = self.get_precision(market)
        # precision of the market ( number of digits after the decimal point)
        digits = int(math.sqrt((int(math.log10(precision)) + 1) ** 2)) + 1
        # Apply the precision
        size = truncate(size, digits)
        # Apply the minimum
        if size < minimum:
            return 0

        return size

```



</details>


#####  Documentation 🔍️

*This method is used to properly get the value to fill the size parameter to post an order on FTX future*  
*markets*  
#####  Parameters ⚙️

- market  
*example "BTC-PERP"*  
- side  
*"buy" or "sell"*  
- size_type  




*currency_1_amount:*  
*size is in currency 1, for the market "BTC-PERP", you have to fill the size with the amount in BTC you want*  
*to buy/sell*  
*currency_2_amount: size is in currency 2, for the market "BTC-PERP", you have to fill the size*  
*with the amount in USD you want to buy/sell*  
*currency_1_percent: size in percent of your available balance,*  
*for the market "BTC-PERP", if you have 1 BTC and you want to sell 0.5 BTC for example, you will have to fill*  
*size parameter with 50 (50% of your 1 BTC)*  
*currency_2_percent: size in percent of your available balance,*  
*for the market "BTC-PERP", if you have 6 USD and you want to buy for 3 USD for example, you will have to fill*  
*size parameter with 50 (50% of your 6 USD)*  
*leverage: size in leverage of your account (e.g 2 is two time your collateral )*  
- size  
*the value you have to fill depend on the size_type*  
- price  
*If you don't fill this parameter, the method will get the market price.*  
- params  




*additional parameters*  

#####  Returns ✉️

*the size of your order*  



# 


####  get_kline 📍

```python
def get_kline(self, market: str, timeframe: str, since: (<class 'str'>, <class 'int'>, <class 'NoneType'>), limit: (<class 'int'>, <class 'NoneType'>), params: (<class 'dict'>, <class 'NoneType'>) = None) -> pandas.core.frame.DataFrame:
```

<details>
<summary>code</summary>

```python
    @only_implemented_types
    def get_kline(self, market: str, timeframe: str, since: (str, int, NoneType), limit: (int, NoneType),
                  params: (dict, NoneType) = None) -> pd.DataFrame:
        """
        [Doc]
        Download kline for a market
        [Params]
        :param market: example "ETH/USD"
        :param timeframe: usually '1y', '1m', '1d', '1w', '1h'...
        :param since: timestamp of the first candle to download
        :param limit: number of candles to download limited by the exchange
        :param params: additional parameters
        [Returns]
        :return: a pandas dataframe
        """
        if params is None:
            params = {}
        kline = self.client.fetch_ohlcv(market, timeframe, since=since, limit=limit, params=params)
        dataframe = pd.DataFrame(kline)
        if dataframe.empty:
            return dataframe
        dataframe.rename(columns={0: 'timestamp', 1: 'open', 2: 'high', 3: 'low', 4: 'close', 5: 'volume'},
                         inplace=True)
        return dataframe

```



</details>


#####  Documentation 🔍️

*Download kline for a market*  
#####  Parameters ⚙️

- market  
*example "ETH/USD"*  
- timeframe  
*usually '1y', '1m', '1d', '1w', '1h'...*  
- since  
*timestamp of the first candle to download*  
- limit  
*number of candles to download limited by the exchange*  
- params  
*additional parameters*  

#####  Returns ✉️

*a pandas dataframe*  



# 


####  get_market 📍

```python
def get_market(self, market: str) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_implemented_types
    def get_market(self, market: str) -> dict:
        """
        [Doc]
        Return some market informations
        [Params]
        :param market: example "ETH/USD"
        [Returns]
        :return: a dict containing market informations ( use the method do see the response )
        """
        return self.client.market(market)

```



</details>


#####  Documentation 🔍️

*Return some market informations*  
#####  Parameters ⚙️

- market  
*example "ETH/USD"*  

#####  Returns ✉️

*a dict containing market informations ( use the method do see the response )*  



# 


####  get_order 📍

```python
def get_order(self, order_id: str, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_order(self, order_id: str, market: str, params: (dict, NoneType) = None) -> dict:
        """
        [Doc]
        Get an FTX order as a dict
        [Params]
        :param order_id: order id
        :param market: market example "ETH/USD"
        :param params: additional parameters
        [Returns]
        :return: the order as a dict as provided by CCXT
        """
        if params is None:
            params = {}
        params.update({'method': 'privateGetOrdersOrderId'})
        return self.client.fetch_order(order_id, market, params=params)

```



</details>


#####  Documentation 🔍️

*Get an FTX order as a dict*  
#####  Parameters ⚙️

- order_id  
*order id*  
- market  
*market example "ETH/USD"*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  



# 


####  get_order_size 📍

```python
def get_order_size(self, market: str, side: str, size_type: str, size: (<class 'float'>, <class 'int'>), price: (<class 'float'>, <class 'int'>, <class 'NoneType'>) = None, params: (<class 'dict'>, <class 'NoneType'>) = None) -> float:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_order_size(self, market: str, side: str, size_type: str, size: (float, int), price: (float, int, NoneType)
    = None, params: (dict, NoneType) = None) -> float:
        """
        [Doc]
        This method is used to properly get the value to fill the size parameter to post an order, please be focused
        when you read parameters description
        [Params]
        :param market: example "BTC/USD"
        :param side: "buy" or "sell"
        :param size_type:
        'currency_1_amount': size is in currency 1, for the market "BTC/USD", you have to fill the size with the amount
        in BTC you want to buy/sell
        'currency_2_amount': size is in currency 2, for the market "BTC/USD", you have to fill the size with the amount
        in USD you want to buy/sell
        'currency_1_percent': size in percent of your available balance, for the market "BTC/USD", if you have 1 BTC and
         you want to sell 0.5 BTC for example, you will have to fill size parameter with 50 (50% of your 1 BTC)
        'currency_2_percent': size in percent of your available balance, for the market "BTC/USD", if you have 6 USD and
         you want to buy for 3 USD for example, you will have to fill size parameter with 50 (50% of your 6 USD)
        :param size: the value you have to fill depend on the size_type
        :param price: If you don't fill this parameter, the method will get the market price.
        :param params: additional parameters
        [Returns]
        :return: the size of your order
        """

        if params is None:
            params = {}
        currency_1_name, currency_2_name = market.split("/")

        # Getting the price
        if price is None:
            if side == "buy":
                price = self.client.fetch_ticker(market)["bid"]
            else:
                price = self.client.fetch_ticker(market)["ask"]

        # Parsing size_type & size
        if size_type == "currency_2_amount":
            size = size / price
        elif size_type == "currency_2_percent":
            balance = self.get_free_balance(currency_2_name, params=params)  # Getting the balance
            size = size / 100 * balance
            size = size / price
        elif size_type == "currency_1_percent":
            balance = self.get_free_balance(currency_1_name, params=params)  # Getting the balance
            size = size / 100 * balance
        elif size_type == "currency_1_amount":
            pass  # Nothing to do
        else:
            raise WrongSizeType

        size = float(size)

        # Parsing size with market minimum order size
        precision, minimum = self.get_precision(market)
        # precision of the market ( number of digits after the decimal point)
        digits = int(math.sqrt((int(math.log10(precision)) + 1) ** 2)) + 1
        # Apply the precision
        size = truncate(size, digits)
        # Apply the minimum
        if size < minimum:
            return 0

        return size

```



</details>


#####  Documentation 🔍️

*This method is used to properly get the value to fill the size parameter to post an order, please be focused*  
*when you read parameters description*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- side  
*"buy" or "sell"*  
- size_type  




*'currency_1_amount': size is in currency 1, for the market "BTC/USD", you have to fill the size with the amount*  
*in BTC you want to buy/sell*  
*'currency_2_amount': size is in currency 2, for the market "BTC/USD", you have to fill the size with the amount*  
*in USD you want to buy/sell*  
*'currency_1_percent': size in percent of your available balance, for the market "BTC/USD", if you have 1 BTC and*  
*you want to sell 0.5 BTC for example, you will have to fill size parameter with 50 (50% of your 1 BTC)*  
*'currency_2_percent': size in percent of your available balance, for the market "BTC/USD", if you have 6 USD and*  
*you want to buy for 3 USD for example, you will have to fill size parameter with 50 (50% of your 6 USD)*  
- size  
*the value you have to fill depend on the size_type*  
- price  
*If you don't fill this parameter, the method will get the market price.*  
- params  
*additional parameters*  

#####  Returns ✉️

*the size of your order*  



# 


####  get_order_status_by_id 📍

```python
def get_order_status_by_id(self, order_id: str, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> str:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_order_status_by_id(self, order_id: str, market: str, params: (dict, NoneType) = None) -> str:
        """
        [Doc]
        Get the status of an order by giving its id
        [Params]
        :param order_id: order id as a string
        :param market: example "BTC/USD"
        :param params: additional parameters
        [Params]
        :return: the status of the order as provided by CCXT
        """

        if params is None:
            params = {}
        order = self.get_order(order_id, market, params=params)

        return order["info"]["status"]

```



</details>


#####  Documentation 🔍️

*Get the status of an order by giving its id*  
#####  Parameters ⚙️

- order_id  
*order id as a string*  
- market  
*example "BTC/USD"*  
- params  
*additional parameters*  
*:return: the status of the order as provided by CCXT*  



# 


####  get_order_status_by_object 📍

```python
def get_order_status_by_object(self, order: dict) -> str:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_order_status_by_object(self, order: dict) -> str:
        """
        [Doc]
        Get the status of an order by giving the dict returned by get_order() or any methods used to post an order
        [Params]
        :param order: order as a dict as provided by CCXT
        [Returns]
        :return: the status of the order as provided by CCXT
        """

        return order["info"]["status"]

```



</details>


#####  Documentation 🔍️

*Get the status of an order by giving the dict returned by get_order() or any methods used to post an order*  
#####  Parameters ⚙️

- order  
*order as a dict as provided by CCXT*  

#####  Returns ✉️

*the status of the order as provided by CCXT*  



# 


####  get_position 📍

```python
def get_position(self, market: str, parsing: bool = True, params: (<class 'dict'>, <class 'NoneType'>) = None) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_position(self, market: str, parsing: bool = True, params: (dict, NoneType) = None) -> dict:
        """
        [Doc]
        This method will return your position on a ftx future market
        [Params]
        :param market: ftx future market, example: "BTC-PERP"
        :param parsing: True if you want EZXT to parse FTX response
        :param params: additional parameters
        [Returns]
        :return: if parsing is set to True return a dict with the following keys:
        market, size, side, entryPrice, estimatedLiquidationPrice, collateral
        """
        if params is None:
            params = {}

        response = self.client.fetch_positions([market], params=params)[0]

        if parsing:
            # Parsing if enable
            position = {'market': response['info']['future'],
                        'size': response['info']['size'],
                        'side': response['info']['side'],
                        'entryPrice': response['entryPrice'],
                        'estimatedLiquidationPrice': response['liquidationPrice'],
                        'collateral': response['collateral']}
            return position
        else:
            return response

```



</details>


#####  Documentation 🔍️

*This method will return your position on a ftx future market*  
#####  Parameters ⚙️

- market  
*ftx future market, example*  
- parsing  
*True if you want EZXT to parse FTX response*  
- params  
*additional parameters*  

#####  Returns ✉️

*if parsing is set to True return a dict with the following keys:*  
*market, size, side, entryPrice, estimatedLiquidationPrice, collateral*  



# 


####  get_precision 📍

```python
def get_precision(self, market: str) -> tuple[float, float]:
```

<details>
<summary>code</summary>

```python
    @only_implemented_types
    def get_precision(self, market: str) -> tuple[float, float]:
        """
        [Doc]
        Get the precision of a market and minimal order size
        [Params]
        :param market: example "ETH/USD"
        [Returns]
        :return: (market precision, minimal size)
        """
        market = self.get_market(market)
        return float(market["precision"]["amount"]), float(market["limits"]["amount"]["min"])

```



</details>


#####  Documentation 🔍️

*Get the precision of a market and minimal order size*  
#####  Parameters ⚙️

- market  
*example "ETH/USD"*  

#####  Returns ✉️

*(market precision, minimal size)*  



# 


####  get_total_account_value 📍

```python
def get_total_account_value(self) -> float:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_total_account_value(self) -> float:
        """
        [Doc]
        Get total FTX account value
        [Returns]
        :return: total account value as a float
        """

        return float(self.get_account_data()['totalAccountValue'])

```



</details>


#####  Documentation 🔍️

*Get total FTX account value*  

#####  Returns ✉️

*total account value as a float*  



# 


####  get_total_collateral 📍

```python
def get_total_collateral(self) -> float:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_total_collateral(self) -> float:
        """
        [Doc]
        Get total FTX account collateral
        [Returns]
        :return: total account collateral as a float
        """

        return float(self.get_account_data()['collateral'])

```



</details>


#####  Documentation 🔍️

*Get total FTX account collateral*  

#####  Returns ✉️

*total account collateral as a float*  



# 


####  load_ohlcv 📍

```python
def load_ohlcv(self, market: str, timeframe: str, since: int, limit: int, output: bool = True, download_size: int = 100, path: (<class 'str'>, <class 'NoneType'>) = 'data/') -> pandas.core.frame.DataFrame:
```

<details>
<summary>code</summary>

```python
    @only_implemented_types
    def load_ohlcv(self, market: str, timeframe: str, since: int, limit: int, output: bool = True,
                   download_size: int = 100, path: (str, NoneType) = "data/") -> pd.DataFrame:
        """
        [Doc]
        Load ohlcv method work as the get_kline method with some more features:
        you can very quickly download a lot of candles using multithreading with just one call.
        you can save your data as a csv file to be able to load it from a file when you need it to gain a lot of speed.
        you can pass -1 wich indirectely mean "now" as the limit to update your data everytime you load it with
        the last candles, the method just download candles you don't have.
        [Params]
        :param market: example "BTC/USD".
        :param timeframe: usually '1y', '1m', '1d', '1w', '1h'...
        :param since: timestamp of the first candle to download.
        :param limit: number of candles you want to download, use -1 to download as many candles as possible and to
        update your dataframe with the last candles if you chose to save your data to the filesystem.
        :param output: Display download and load informations, nottably the progress bar.
        :param download_size: number of requests sheduled at the same time, increase this parameter may cause some
        issues ! Decrease this parameter will make the download slower but you can do it if you encounter some issues.
        :param path: None will disable the data saving to the file system and everytime you call this method,
        data will be downloaded. If you pass a path as a string to this parameter or let the default value, data will
        be saved to this path as csv files and the method will check to this path if a file exists with data you want
        to load.
        [Returns]
        :return: a pandas dataframe indexed from 0 to your number of candles minus one with these columns :
        'timestamp' | 'open' | 'high' | 'low' | 'close' | 'volume'
        """

        # mkdir if path doesn't exist
        if path is not None:
            if not os.path.exists(path):
                os.mkdir(path)

        def append(df):
            """
            This method update a dataframe with new candles
            """
            print(f"{Colors.PURPLE} EZXT is updating your data with new candles {Colors.END}")
            # time between 2 rows + last timestamp
            _since = int(df.iloc[1]["timestamp"] - df.iloc[0]["timestamp"] + df.iloc[-1]["timestamp"])
            _limit = int((time.time() * 1000 - _since) / 60000 + 100)
            _df = self.__download__(market, timeframe, _since, _limit, output=output, download_size=download_size)
            df = pd.concat([df, _df], ignore_index=True)
            return df

        # Check if user want to enable file system
        if path is None:
            # Case 1 - saving to file system disable
            if limit == -1:  # We download in this case as many candles as possible
                now = time.time() * 1000
                limit = int(
                    (now - since) / 60 + 100)  # We could have set here a super high number for the limit parameter
                # but we are doing it here in a cleaner way

            return self.__download__(market, timeframe, since, limit, output, download_size)

            pass
        else:
            # File system enabled, check if our data was already saved in a file
            filename = self.__get_file_name__(market, timeframe, since, limit)
            fullpath = path + filename
            if os.path.exists(fullpath):
                # Case 2 - File system enable, data was already downloaded, we load it
                dataframe = pd.read_csv(fullpath, index_col=0)
                # Check if we have to update the dataframe
                if limit == -1:
                    dataframe = append(dataframe)
                    # We save the new dataframe
                    dataframe.to_csv(path + filename)

                return dataframe
            else:
                # Case 3 - We download & save market data
                filename = self.__get_file_name__(market, timeframe, since, limit)
                if limit == -1:  # We download in this case as many candles as possible
                    limit = int((time.time() * 1000 - since) / 60000 + 100)
                dataframe = self.__download__(market, timeframe, since, limit, output, download_size)
                # We save the new dataframe
                dataframe.to_csv(path + filename)

                return dataframe

```



</details>


#####  Documentation 🔍️

*Load ohlcv method work as the get_kline method with some more features:*  
*you can very quickly download a lot of candles using multithreading with just one call.*  
*you can save your data as a csv file to be able to load it from a file when you need it to gain a lot of speed.*  
*you can pass -1 wich indirectely mean "now" as the limit to update your data everytime you load it with*  
*the last candles, the method just download candles you don't have.*  
#####  Parameters ⚙️

- market  
*example "BTC/USD".*  
- timeframe  
*usually '1y', '1m', '1d', '1w', '1h'...*  
- since  
*timestamp of the first candle to download.*  
- limit  
*number of candles you want to download, use -1 to download as many candles as possible and to*  
*update your dataframe with the last candles if you chose to save your data to the filesystem.*  
- output  
*Display download and load informations, nottably the progress bar.*  
- download_size  
*number of requests sheduled at the same time, increase this parameter may cause some*  
*issues ! Decrease this parameter will make the download slower but you can do it if you encounter some issues.*  
- path  
*None will disable the data saving to the file system and everytime you call this method,*  
*data will be downloaded. If you pass a path as a string to this parameter or let the default value, data will*  
*be saved to this path as csv files and the method will check to this path if a file exists with data you want*  
*to load.*  

#####  Returns ✉️

*a pandas dataframe indexed from 0 to your number of candles minus one with these columns :*  
*'timestamp' | 'open' | 'high' | 'low' | 'close' | 'volume'*  



# 


####  post_limit_order 📍

```python
def post_limit_order(self, market: str, side: str, size: (<class 'float'>, <class 'int'>), price: (<class 'float'>, <class 'int'>), params: (<class 'dict'>, <class 'NoneType'>) = None) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def post_limit_order(self, market: str, side: str, size: (float, int), price: (float, int),
                         params: (dict, NoneType) = None) -> dict:
        """
        [Doc]
        Post a limit order
        [Params]
        :param market: example "BTC/USD"
        :param side: "buy" or "sell"
        :param size: the size of the order, it's recommended to use get_order_size method
        :param price: trigger price of the order
        :param params: additional parameters
        [Returns]
        :return: the order as a dict as provided by CCXT
        """

        if params is None:
            params = {}
        if size <= 0:
            return {}

        return self.client.create_order(symbol=market, type="limit", side=side, amount=size, price=price,
                                        params=params)

```



</details>


#####  Documentation 🔍️

*Post a limit order*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- side  
*"buy" or "sell"*  
- size  
*the size of the order, it's recommended to use get_order_size method*  
- price  
*trigger price of the order*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  



# 


####  post_market_order 📍

```python
def post_market_order(self, market: str, side: str, size: (<class 'float'>, <class 'int'>), params: (<class 'dict'>, <class 'NoneType'>) = None) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def post_market_order(self, market: str, side: str, size: (float, int), params: (dict, NoneType) = None) -> dict:
        """
        [Doc]
        Post a market order
        [Params]
        :param market: example "BTC/USD"
        :param side: "buy" or "sell"
        :param size: the size of the order, it's recommended to use get_order_size method
        :param params: additional parameters
        [Returns]
        :return: the order as a dict as provided by CCXT
        """

        if params is None:
            params = {}
        if size <= 0:
            return {}

        return self.client.create_order(symbol=market, type="market", side=side, amount=size, params=params)

```



</details>


#####  Documentation 🔍️

*Post a market order*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- side  
*"buy" or "sell"*  
- size  
*the size of the order, it's recommended to use get_order_size method*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  



# 


####  post_stop_loss_order 📍

```python
def post_stop_loss_order(self, market: str, side: str, size: (<class 'float'>, <class 'int'>), price: (<class 'float'>, <class 'int'>), params: (<class 'dict'>, <class 'NoneType'>) = None) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def post_stop_loss_order(self, market: str, side: str, size: (float, int), price: (float, int),
                             params: (dict, NoneType) = None) -> dict:
        """
        [Doc]
        Post a stop order
        [Params]
        :param market: example "BTC/USD"
        :param side: "buy" or "sell"
        :param size: the size of the order, it's recommended to use get_order_size method
        :param price: trigger price of the order
        :param params: additional parameters
        [Returns]
        :return: the order as a dict as provided by CCXT
        """

        if params is None:
            params = {}
        if size <= 0:
            return {}

        params.update({"stopPrice": price})

        return self.client.create_order(symbol=market, type="stop", side=side, amount=size, price=price,
                                        params=params)

```



</details>


#####  Documentation 🔍️

*Post a stop order*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- side  
*"buy" or "sell"*  
- size  
*the size of the order, it's recommended to use get_order_size method*  
- price  
*trigger price of the order*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  



# 


####  post_take_profit_order 📍

```python
def post_take_profit_order(self, market: str, side: str, size: (<class 'float'>, <class 'int'>), price: (<class 'float'>, <class 'int'>), params: (<class 'dict'>, <class 'NoneType'>) = None) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def post_take_profit_order(self, market: str, side: str, size: (float, int), price: (float, int),
                               params: (dict, NoneType) = None) -> dict:
        """
        [Doc]
        Post a tp order
        [Params]
        :param market: example "BTC/USD"
        :param side: "buy" or "sell"
        :param size: the size of the order, it's recommended to use get_order_size method
        :param price: trigger price of the order
        :param params: additional parameters
        [Returns]
        :return: the order as a dict as provided by CCXT
        """

        if params is None:
            params = {}
        if size <= 0:
            return {}

        params.update({"triggerPrice": price})

        return self.client.create_order(symbol=market, type='takeProfit', side=side, amount=size,
                                        params=params)

```



</details>


#####  Documentation 🔍️

*Post a tp order*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- side  
*"buy" or "sell"*  
- size  
*the size of the order, it's recommended to use get_order_size method*  
- price  
*trigger price of the order*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  


---

### 📌 WrappedBinanceClient 


####  __init__ 📍

```python
def __init__(self):
```

<details>
<summary>code</summary>

```python
    def __init__(self):
        """
        [Doc]
        Instantiate binance ccxt client
        """
        super().__init__(ccxt.binance)

```



</details>


#####  Documentation 🔍️

*Instantiate binance ccxt client*  



# 


####  authenticate_client 📍

```python
def authenticate_client(self, api_key: str, api_secret: str, enable_rate_limit: bool = True):
```

<details>
<summary>code</summary>

```python
    @only_implemented_types
    def authenticate_client(self, api_key: str, api_secret: str,
                            enable_rate_limit: bool = True):
        """
        [Doc]
        Authenticate your client to acces private API
        [Params]
        :param api_key: api key in your exchange settings
        :param api_secret: api secret in your exchange settings
        :param enable_rate_limit: True to activate the control of the ratelimit
        """

        self.client = self.exchange({
            'apiKey': api_key,
            'secret': api_secret,
            'enableRateLimit': enable_rate_limit
        })
        self.ClientState = ClientState.AUTHENTICATED

```



</details>


#####  Documentation 🔍️

*Authenticate your client to acces private API*  
#####  Parameters ⚙️

- api_key  
*api key in your exchange settings*  
- api_secret  
*api secret in your exchange settings*  
- enable_rate_limit  
*True to activate the control of the ratelimit*  



# 


####  cancel_order_by_id 📍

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


#####  Documentation 🔍️

*Cancel an order by giving its id*  
#####  Parameters ⚙️

- order_id  
*order id as a string*  
- market  
*example "BTC/USD"*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  



# 


####  cancel_order_by_object 📍

```python
def cancel_order_by_object(self, order: dict, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def cancel_order_by_object(self, order: dict, market: str, params: (dict, NoneType) = None) -> dict:
        """
        [Doc]
        Cancel an order by giving the dict returned by get_order() or any methods used to post an order
        [Params]
        :param order: order as a dict as provided by CCXT or EZXT get_order method
        :param market: example "BTC/USD"
        :param params: additional parameters
        [Returns]
        :return: the order as a dict as provided by CCXT
        """

        if params is None:
            params = {}
        return self.client.cancel_order(order["info"]["id"], market, params=params)

```



</details>


#####  Documentation 🔍️

*Cancel an order by giving the dict returned by get_order() or any methods used to post an order*  
#####  Parameters ⚙️

- order  
*order as a dict as provided by CCXT or EZXT get_order method*  
- market  
*example "BTC/USD"*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  



# 


####  enable_testnet 📍

```python
def enable_testnet(self):
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    def enable_testnet(self):
        """
        [Doc]
        Enable the testnet
        """
        self.client.set_sandbox_mode(True)

```



</details>


#####  Documentation 🔍️

*Enable the testnet*  



# 


####  get_all_open_orders 📍

```python
def get_all_open_orders(self, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> list:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_all_open_orders(self, market: str, params: (dict, NoneType) = None) -> list:
        """
        [Doc]
        Return all open orders of a specific market or not
        [Params]
        :param market: example "BTC/USD"
        :param params: additional parameters
        [Returns]
        :return: orders as list of dict as provided by CCXT
        """
        if params is None:
            params = {}
        return self.client.fetch_open_orders(symbol=market, params=params)

```



</details>


#####  Documentation 🔍️

*Return all open orders of a specific market or not*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- params  
*additional parameters*  

#####  Returns ✉️

*orders as list of dict as provided by CCXT*  



# 


####  get_all_orders 📍

```python
def get_all_orders(self, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> list:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_all_orders(self, market: str, params: (dict, NoneType) = None) -> list:
        """
        [Doc]
        Return all orders of a specific market or not
        [Params]
        :param market: example "BTC/USD"
        :param params: additional parameters
        [Returns]
        :return: orders as list of dict as provided by CCXT
        """
        if params is None:
            params = {}
        return self.client.fetch_orders(symbol=market, params=params)

```



</details>


#####  Documentation 🔍️

*Return all orders of a specific market or not*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- params  
*additional parameters*  

#####  Returns ✉️

*orders as list of dict as provided by CCXT*  



# 


####  get_ask 📍

```python
def get_ask(self, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> (<class 'int'>, <class 'float'>):
```

<details>
<summary>code</summary>

```python
    @load_markets
    @only_implemented_types
    def get_ask(self, market: str, params: (dict, NoneType) = None) -> (int, float):
        """
        [Doc]
        Return ask price of a market
        [Params]
        :param market: example: "BTC/USD"
        :param params: additional parameters
        [Returns]
        :return: ask price
        """
        if params is None:
            params = {}
        return int(self.client.fetch_ticker(market, params=params)["ask"])

```



</details>


#####  Documentation 🔍️

*Return ask price of a market*  
#####  Parameters ⚙️

- market  
*example*  
- params  
*additional parameters*  

#####  Returns ✉️

*ask price*  



# 


####  get_balance 📍

```python
def get_balance(self, token: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> float:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @load_markets
    @only_implemented_types
    def get_balance(self, token: str, params: (dict, NoneType) = None) -> float:
        """
        [Doc]
        Return total balance of an asset
        [Params]
        :param token: example: 'BTC'
        :param params: additional parameters
        [Returns]
        :return: total balance
        """
        if params is None:
            params = {}
        balances = self.client.fetch_balance(params=params)
        balance = balances.get(token, {})
        total = balance.get('total', 0)
        return float(total)

```



</details>


#####  Documentation 🔍️

*Return total balance of an asset*  
#####  Parameters ⚙️

- token  
*example*  
- params  
*additional parameters*  

#####  Returns ✉️

*total balance*  



# 


####  get_bid 📍

```python
def get_bid(self, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> (<class 'int'>, <class 'float'>):
```

<details>
<summary>code</summary>

```python
    @load_markets
    @only_implemented_types
    def get_bid(self, market: str, params: (dict, NoneType) = None) -> (int, float):
        """
        [Doc]
        Return bid price of a market
        [Params]
        :param market: Example: "BTC/USD"
        :param params: Additional parameters
        [Returns]
        :return: bid price
        """
        if params is None:
            params = {}
        return int(self.client.fetch_ticker(market, params=params)["bid"])

```



</details>


#####  Documentation 🔍️

*Return bid price of a market*  
#####  Parameters ⚙️

- market  
*Example*  
- params  
*Additional parameters*  

#####  Returns ✉️

*bid price*  



# 


####  get_free_balance 📍

```python
def get_free_balance(self, token: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> float:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @load_markets
    @only_implemented_types
    def get_free_balance(self, token: str, params: (dict, NoneType) = None) -> float:
        """
        [Doc]
        Return available balance of an asset
        [Params]
        :param token: example: 'BTC'
        :param params: additional parameters
        [Return]
        :return: available balance
        """
        if params is None:
            params = {}
        balances = self.client.fetch_balance(params=params)
        balance = balances.get(token, {})
        free = balance.get('free', 0)
        return float(free)

```



</details>


#####  Documentation 🔍️

*Return available balance of an asset*  
#####  Parameters ⚙️

- token  
*example*  
- params  
*additional parameters*  
*[Return]*  
*:return: available balance*  



# 


####  get_kline 📍

```python
def get_kline(self, market: str, timeframe: str, since: (<class 'str'>, <class 'int'>, <class 'NoneType'>), limit: (<class 'int'>, <class 'NoneType'>), params: (<class 'dict'>, <class 'NoneType'>) = None) -> pandas.core.frame.DataFrame:
```

<details>
<summary>code</summary>

```python
    @only_implemented_types
    def get_kline(self, market: str, timeframe: str, since: (str, int, NoneType), limit: (int, NoneType),
                  params: (dict, NoneType) = None) -> pd.DataFrame:
        """
        [Doc]
        Download kline for a market
        [Params]
        :param market: example "ETH/USD"
        :param timeframe: usually '1y', '1m', '1d', '1w', '1h'...
        :param since: timestamp of the first candle to download
        :param limit: number of candles to download limited by the exchange
        :param params: additional parameters
        [Returns]
        :return: a pandas dataframe
        """
        if params is None:
            params = {}
        kline = self.client.fetch_ohlcv(market, timeframe, since=since, limit=limit, params=params)
        dataframe = pd.DataFrame(kline)
        if dataframe.empty:
            return dataframe
        dataframe.rename(columns={0: 'timestamp', 1: 'open', 2: 'high', 3: 'low', 4: 'close', 5: 'volume'},
                         inplace=True)
        return dataframe

```



</details>


#####  Documentation 🔍️

*Download kline for a market*  
#####  Parameters ⚙️

- market  
*example "ETH/USD"*  
- timeframe  
*usually '1y', '1m', '1d', '1w', '1h'...*  
- since  
*timestamp of the first candle to download*  
- limit  
*number of candles to download limited by the exchange*  
- params  
*additional parameters*  

#####  Returns ✉️

*a pandas dataframe*  



# 


####  get_market 📍

```python
def get_market(self, market: str) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_implemented_types
    def get_market(self, market: str) -> dict:
        """
        [Doc]
        Return some market informations
        [Params]
        :param market: example "ETH/USD"
        [Returns]
        :return: a dict containing market informations ( use the method do see the response )
        """
        return self.client.market(market)

```



</details>


#####  Documentation 🔍️

*Return some market informations*  
#####  Parameters ⚙️

- market  
*example "ETH/USD"*  

#####  Returns ✉️

*a dict containing market informations ( use the method do see the response )*  



# 


####  get_order 📍

```python
def get_order(self, order_id: str, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_order(self, order_id: str, market: str, params: (dict, NoneType) = None) -> dict:
        """
        [Doc]
        Get an order as a dict
        [Params]
        :param order_id: order id
        :param market: market example "ETH/USD"
        :param params: additional parameters
        [Returns]
        :return: the order as a dict as provided by CCXT
        """
        if params is None:
            params = {}
        return self.client.fetch_order(order_id, market, params=params)

```



</details>


#####  Documentation 🔍️

*Get an order as a dict*  
#####  Parameters ⚙️

- order_id  
*order id*  
- market  
*market example "ETH/USD"*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  



# 


####  get_order_size 📍

```python
def get_order_size(self, market: str, side: str, size_type: str, size: (<class 'float'>, <class 'int'>), price: (<class 'float'>, <class 'int'>, <class 'NoneType'>) = None, params: (<class 'dict'>, <class 'NoneType'>) = None) -> float:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_order_size(self, market: str, side: str, size_type: str, size: (float, int), price: (float, int, NoneType)
    = None, params: (dict, NoneType) = None) -> float:
        """
        [Doc]
        This method is used to properly get the value to fill the size parameter to post an order, please be focused
        when you read parameters description
        [Params]
        :param market: example "BTC/USD"
        :param side: "buy" or "sell"
        :param size_type:
        'currency_1_amount': size is in currency 1, for the market "BTC/USD", you have to fill the size with the amount
        in BTC you want to buy/sell
        'currency_2_amount': size is in currency 2, for the market "BTC/USD", you have to fill the size with the amount
        in USD you want to buy/sell
        'currency_1_percent': size in percent of your available balance, for the market "BTC/USD", if you have 1 BTC and
         you want to sell 0.5 BTC for example, you will have to fill size parameter with 50 (50% of your 1 BTC)
        'currency_2_percent': size in percent of your available balance, for the market "BTC/USD", if you have 6 USD and
         you want to buy for 3 USD for example, you will have to fill size parameter with 50 (50% of your 6 USD)
        :param size: the value you have to fill depend on the size_type
        :param price: If you don't fill this parameter, the method will get the market price.
        :param params: additional parameters
        [Returns]
        :return: the size of your order
        """

        if params is None:
            params = {}
        currency_1_name, currency_2_name = market.split("/")

        # Getting the price
        if price is None:
            if side == "buy":
                price = self.client.fetch_ticker(market)["bid"]
            else:
                price = self.client.fetch_ticker(market)["ask"]

        # Parsing size_type & size
        if size_type == "currency_2_amount":
            size = size / price
        elif size_type == "currency_2_percent":
            balance = self.get_free_balance(currency_2_name, params=params)  # Getting the balance
            size = size / 100 * balance
            size = size / price
        elif size_type == "currency_1_percent":
            balance = self.get_free_balance(currency_1_name, params=params)  # Getting the balance
            size = size / 100 * balance
        elif size_type == "currency_1_amount":
            pass  # Nothing to do
        else:
            raise WrongSizeType

        size = float(size)

        # Parsing size with market minimum order size
        precision, minimum = self.get_precision(market)
        # precision of the market ( number of digits after the decimal point)
        digits = int(math.sqrt((int(math.log10(precision)) + 1) ** 2)) + 1
        # Apply the precision
        size = truncate(size, digits)
        # Apply the minimum
        if size < minimum:
            return 0

        return size

```



</details>


#####  Documentation 🔍️

*This method is used to properly get the value to fill the size parameter to post an order, please be focused*  
*when you read parameters description*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- side  
*"buy" or "sell"*  
- size_type  




*'currency_1_amount': size is in currency 1, for the market "BTC/USD", you have to fill the size with the amount*  
*in BTC you want to buy/sell*  
*'currency_2_amount': size is in currency 2, for the market "BTC/USD", you have to fill the size with the amount*  
*in USD you want to buy/sell*  
*'currency_1_percent': size in percent of your available balance, for the market "BTC/USD", if you have 1 BTC and*  
*you want to sell 0.5 BTC for example, you will have to fill size parameter with 50 (50% of your 1 BTC)*  
*'currency_2_percent': size in percent of your available balance, for the market "BTC/USD", if you have 6 USD and*  
*you want to buy for 3 USD for example, you will have to fill size parameter with 50 (50% of your 6 USD)*  
- size  
*the value you have to fill depend on the size_type*  
- price  
*If you don't fill this parameter, the method will get the market price.*  
- params  
*additional parameters*  

#####  Returns ✉️

*the size of your order*  



# 


####  get_order_status_by_id 📍

```python
def get_order_status_by_id(self, order_id: str, market: str, params: (<class 'dict'>, <class 'NoneType'>) = None) -> str:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_order_status_by_id(self, order_id: str, market: str, params: (dict, NoneType) = None) -> str:
        """
        [Doc]
        Get the status of an order by giving its id
        [Params]
        :param order_id: order id as a string
        :param market: example "BTC/USD"
        :param params: additional parameters
        [Params]
        :return: the status of the order as provided by CCXT
        """

        if params is None:
            params = {}
        order = self.get_order(order_id, market, params=params)

        return order["info"]["status"]

```



</details>


#####  Documentation 🔍️

*Get the status of an order by giving its id*  
#####  Parameters ⚙️

- order_id  
*order id as a string*  
- market  
*example "BTC/USD"*  
- params  
*additional parameters*  
*:return: the status of the order as provided by CCXT*  



# 


####  get_order_status_by_object 📍

```python
def get_order_status_by_object(self, order: dict) -> str:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def get_order_status_by_object(self, order: dict) -> str:
        """
        [Doc]
        Get the status of an order by giving the dict returned by get_order() or any methods used to post an order
        [Params]
        :param order: order as a dict as provided by CCXT
        [Returns]
        :return: the status of the order as provided by CCXT
        """

        return order["info"]["status"]

```



</details>


#####  Documentation 🔍️

*Get the status of an order by giving the dict returned by get_order() or any methods used to post an order*  
#####  Parameters ⚙️

- order  
*order as a dict as provided by CCXT*  

#####  Returns ✉️

*the status of the order as provided by CCXT*  



# 


####  get_precision 📍

```python
def get_precision(self, market: str) -> tuple[float, float]:
```

<details>
<summary>code</summary>

```python
    @only_implemented_types
    def get_precision(self, market: str) -> tuple[float, float]:
        """
        [Doc]
        Get the precision of a market and minimal order size
        [Params]
        :param market: example "ETH/USD"
        [Returns]
        :return: (market precision, minimal size)
        """
        market = self.get_market(market)
        return float(market["precision"]["amount"]), float(market["limits"]["amount"]["min"])

```



</details>


#####  Documentation 🔍️

*Get the precision of a market and minimal order size*  
#####  Parameters ⚙️

- market  
*example "ETH/USD"*  

#####  Returns ✉️

*(market precision, minimal size)*  



# 


####  load_ohlcv 📍

```python
def load_ohlcv(self, market: str, timeframe: str, since: int, limit: int, output: bool = True, download_size: int = 100, path: (<class 'str'>, <class 'NoneType'>) = 'data/') -> pandas.core.frame.DataFrame:
```

<details>
<summary>code</summary>

```python
    @only_implemented_types
    def load_ohlcv(self, market: str, timeframe: str, since: int, limit: int, output: bool = True,
                   download_size: int = 100, path: (str, NoneType) = "data/") -> pd.DataFrame:
        """
        [Doc]
        Load ohlcv method work as the get_kline method with some more features:
        you can very quickly download a lot of candles using multithreading with just one call.
        you can save your data as a csv file to be able to load it from a file when you need it to gain a lot of speed.
        you can pass -1 wich indirectely mean "now" as the limit to update your data everytime you load it with
        the last candles, the method just download candles you don't have.
        [Params]
        :param market: example "BTC/USD".
        :param timeframe: usually '1y', '1m', '1d', '1w', '1h'...
        :param since: timestamp of the first candle to download.
        :param limit: number of candles you want to download, use -1 to download as many candles as possible and to
        update your dataframe with the last candles if you chose to save your data to the filesystem.
        :param output: Display download and load informations, nottably the progress bar.
        :param download_size: number of requests sheduled at the same time, increase this parameter may cause some
        issues ! Decrease this parameter will make the download slower but you can do it if you encounter some issues.
        :param path: None will disable the data saving to the file system and everytime you call this method,
        data will be downloaded. If you pass a path as a string to this parameter or let the default value, data will
        be saved to this path as csv files and the method will check to this path if a file exists with data you want
        to load.
        [Returns]
        :return: a pandas dataframe indexed from 0 to your number of candles minus one with these columns :
        'timestamp' | 'open' | 'high' | 'low' | 'close' | 'volume'
        """

        # mkdir if path doesn't exist
        if path is not None:
            if not os.path.exists(path):
                os.mkdir(path)

        def append(df):
            """
            This method update a dataframe with new candles
            """
            print(f"{Colors.PURPLE} EZXT is updating your data with new candles {Colors.END}")
            # time between 2 rows + last timestamp
            _since = int(df.iloc[1]["timestamp"] - df.iloc[0]["timestamp"] + df.iloc[-1]["timestamp"])
            _limit = int((time.time() * 1000 - _since) / 60000 + 100)
            _df = self.__download__(market, timeframe, _since, _limit, output=output, download_size=download_size)
            df = pd.concat([df, _df], ignore_index=True)
            return df

        # Check if user want to enable file system
        if path is None:
            # Case 1 - saving to file system disable
            if limit == -1:  # We download in this case as many candles as possible
                now = time.time() * 1000
                limit = int(
                    (now - since) / 60 + 100)  # We could have set here a super high number for the limit parameter
                # but we are doing it here in a cleaner way

            return self.__download__(market, timeframe, since, limit, output, download_size)

            pass
        else:
            # File system enabled, check if our data was already saved in a file
            filename = self.__get_file_name__(market, timeframe, since, limit)
            fullpath = path + filename
            if os.path.exists(fullpath):
                # Case 2 - File system enable, data was already downloaded, we load it
                dataframe = pd.read_csv(fullpath, index_col=0)
                # Check if we have to update the dataframe
                if limit == -1:
                    dataframe = append(dataframe)
                    # We save the new dataframe
                    dataframe.to_csv(path + filename)

                return dataframe
            else:
                # Case 3 - We download & save market data
                filename = self.__get_file_name__(market, timeframe, since, limit)
                if limit == -1:  # We download in this case as many candles as possible
                    limit = int((time.time() * 1000 - since) / 60000 + 100)
                dataframe = self.__download__(market, timeframe, since, limit, output, download_size)
                # We save the new dataframe
                dataframe.to_csv(path + filename)

                return dataframe

```



</details>


#####  Documentation 🔍️

*Load ohlcv method work as the get_kline method with some more features:*  
*you can very quickly download a lot of candles using multithreading with just one call.*  
*you can save your data as a csv file to be able to load it from a file when you need it to gain a lot of speed.*  
*you can pass -1 wich indirectely mean "now" as the limit to update your data everytime you load it with*  
*the last candles, the method just download candles you don't have.*  
#####  Parameters ⚙️

- market  
*example "BTC/USD".*  
- timeframe  
*usually '1y', '1m', '1d', '1w', '1h'...*  
- since  
*timestamp of the first candle to download.*  
- limit  
*number of candles you want to download, use -1 to download as many candles as possible and to*  
*update your dataframe with the last candles if you chose to save your data to the filesystem.*  
- output  
*Display download and load informations, nottably the progress bar.*  
- download_size  
*number of requests sheduled at the same time, increase this parameter may cause some*  
*issues ! Decrease this parameter will make the download slower but you can do it if you encounter some issues.*  
- path  
*None will disable the data saving to the file system and everytime you call this method,*  
*data will be downloaded. If you pass a path as a string to this parameter or let the default value, data will*  
*be saved to this path as csv files and the method will check to this path if a file exists with data you want*  
*to load.*  

#####  Returns ✉️

*a pandas dataframe indexed from 0 to your number of candles minus one with these columns :*  
*'timestamp' | 'open' | 'high' | 'low' | 'close' | 'volume'*  



# 


####  post_limit_order 📍

```python
def post_limit_order(self, market: str, side: str, size: (<class 'float'>, <class 'int'>), price: (<class 'float'>, <class 'int'>), params: (<class 'dict'>, <class 'NoneType'>) = None) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def post_limit_order(self, market: str, side: str, size: (float, int), price: (float, int),
                         params: (dict, NoneType) = None) -> dict:
        """
        [Doc]
        Post a limit order
        [Params]
        :param market: example "BTC/USD"
        :param side: "buy" or "sell"
        :param size: the size of the order, it's recommended to use get_order_size method
        :param price: trigger price of the order
        :param params: additional parameters
        [Returns]
        :return: the order as a dict as provided by CCXT
        """

        if params is None:
            params = {}
        if size <= 0:
            return {}

        return self.client.create_order(symbol=market, type="limit", side=side, amount=size, price=price,
                                        params=params)

```



</details>


#####  Documentation 🔍️

*Post a limit order*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- side  
*"buy" or "sell"*  
- size  
*the size of the order, it's recommended to use get_order_size method*  
- price  
*trigger price of the order*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  



# 


####  post_market_order 📍

```python
def post_market_order(self, market: str, side: str, size: (<class 'float'>, <class 'int'>), params: (<class 'dict'>, <class 'NoneType'>) = None) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def post_market_order(self, market: str, side: str, size: (float, int), params: (dict, NoneType) = None) -> dict:
        """
        [Doc]
        Post a market order
        [Params]
        :param market: example "BTC/USD"
        :param side: "buy" or "sell"
        :param size: the size of the order, it's recommended to use get_order_size method
        :param params: additional parameters
        [Returns]
        :return: the order as a dict as provided by CCXT
        """

        if params is None:
            params = {}
        if size <= 0:
            return {}

        return self.client.create_order(symbol=market, type="market", side=side, amount=size, params=params)

```



</details>


#####  Documentation 🔍️

*Post a market order*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- side  
*"buy" or "sell"*  
- size  
*the size of the order, it's recommended to use get_order_size method*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  



# 


####  post_stop_loss_order 📍

```python
def post_stop_loss_order(self, market: str, side: str, size: (<class 'float'>, <class 'int'>), price: (<class 'float'>, <class 'int'>), params: (<class 'dict'>, <class 'NoneType'>) = None) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def post_stop_loss_order(self, market: str, side: str, size: (float, int), price: (float, int),
                             params: (dict, NoneType) = None) -> dict:
        """
        [Doc]
        Post a stop order
        [Params]
        :param market: example "BTC/USD"
        :param side: "buy" or "sell"
        :param size: the size of the order, it's recommended to use get_order_size method
        :param price: trigger price of the order
        :param params: additional parameters
        [Returns]
        :return: the order as a dict as provided by CCXT
        """

        if params is None:
            params = {}
        if size <= 0:
            return {}

        params.update({"stopPrice": price})

        return self.client.create_order(symbol=market, type="stop", side=side, amount=size, price=price,
                                        params=params)

```



</details>


#####  Documentation 🔍️

*Post a stop order*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- side  
*"buy" or "sell"*  
- size  
*the size of the order, it's recommended to use get_order_size method*  
- price  
*trigger price of the order*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  



# 


####  post_take_profit_order 📍

```python
def post_take_profit_order(self, market: str, side: str, size: (<class 'float'>, <class 'int'>), price: (<class 'float'>, <class 'int'>), params: (<class 'dict'>, <class 'NoneType'>) = None) -> dict:
```

<details>
<summary>code</summary>

```python
    @only_authenticated
    @only_implemented_types
    def post_take_profit_order(self, market: str, side: str, size: (float, int), price: (float, int),
                               params: (dict, NoneType) = None) -> dict:
        """
        [Doc]
        Post a tp order
        [Params]
        :param market: example "BTC/USD"
        :param side: "buy" or "sell"
        :param size: the size of the order, it's recommended to use get_order_size method
        :param price: trigger price of the order
        :param params: additional parameters
        [Returns]
        :return: the order as a dict as provided by CCXT
        """

        if params is None:
            params = {}
        if size <= 0:
            return {}

        params.update({"triggerPrice": price})

        return self.client.create_order(symbol=market, type='takeProfit', side=side, amount=size,
                                        params=params)

```



</details>


#####  Documentation 🔍️

*Post a tp order*  
#####  Parameters ⚙️

- market  
*example "BTC/USD"*  
- side  
*"buy" or "sell"*  
- size  
*the size of the order, it's recommended to use get_order_size method*  
- price  
*trigger price of the order*  
- params  
*additional parameters*  

#####  Returns ✉️

*the order as a dict as provided by CCXT*  

---









