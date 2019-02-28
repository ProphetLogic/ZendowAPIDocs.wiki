The Donate Page is a custom style payment page that allows you to customize a bit more of the look and feel as well as functionality of your donation. In addition to our regular tip pages the donation page allows you to customize:

* Automatic Preset Ranges
* Fixed Tip Amounts 
* Promotoer Tokens

These things are customized with the addition of standard url query parameters to your base donate URL. Currently available you can append: 

1. `?amount=[number]`
2. `?rangeBase=[number]`
3. `?promoterToken=[token]`

The parameters are optional and will resolve as necessary, invalid values will be ignored or defaulted appropriately. Now lets walk through an example of each query param and what it changes. Remember that the default donate page allows for a custom amount and includes 3 default amount buttons $5, $10, and $15. Query parameters generally change this behavior in some way. 

The following examples will assume that our basic donate link is: `https://www.zendowapp.com/donate/12345ABCDE`

### Fixed Amounts 
You can specify a fixed donation amount from generated links by adding `?amount=[number]` to your URL. This will take the end user to a donation page that does not allow numeric input. For example if you wanted all donations to be $25 the button on your page would look something like 

```
<a href="https://www.zendowapp.com/donate/12345ABCDE?amount=25">
    <button>Donate!</button>
</a>
```
note that we have appended the query param to the end of the donate URL `https://www.zendowapp.com/donate/12345ABCDE`**`?amount=25`**`





