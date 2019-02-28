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
You can specify a fixed donation amount (in cents) from generated links by adding `?amount=[number]` to your URL. This will take the end user to a donation page that does not allow numeric input. For example if you wanted all donations to be $25 the button on your page would look something like 

```
<a href="https://www.zendowapp.com/donate/12345ABCDE?amount=2500">
    <button>Donate!</button>
</a>
```
note that we have appended the query param to the end of the donate URL `https://www.zendowapp.com/donate/12345ABCDE`**`?amount=2500`**

_**NOTE: The amount value passed in, is in cents so $25 is passed in as 2500**_

### Auto Range Base
The default automatic range buttons are set to $5, $10, and $15. Which are simply multiples of the range base, in this case $5. This base is customizable with the query parameter `?rangeBase=[number]`. The base number is used to compute the reset of the buttons as multiples of the base. For example if you pass in `?rangeBase=10` the buttons will be preset to `$10`, `$20`, `$30`. A full button example would look something like: 

```
<a href="https://www.zendowapp.com/donate/12345ABCDE?rangeBase=10">
    <button>Donate!</button>
</a>
```

### Promoter Links
In some cases you may want to track where payments are coming from for a given content item. We allow you to add a "promoter" to a content item by generating a custom promotion link for that outlet. To make things easier promoters have a unique code that can be used as a query param to the donate link. This code is added with the query param `?promoterToken=[token]`. The token simply logs where the donation was forwarded from and allows you to see this data in your payment breakout reports and other analytics methods on the platform. Lets say your friend bob was also promoting your content. Bob would be assigned a promoter code like `98765UVWXYZ` which you can then use to add to the donate link via the query param.

An example of a donate link that bob is promoting might look something like: 
```
<a href="https://www.zendowapp.com/donate/12345ABCDE?promoterToken=98765UVWXYZ">
    <button>Donate!</button>
</a>
```








