If you enable the 'OShop Locations' feature, before testing or deployment, you must configure it first.

**Orchard Admin Dashboard > OShop > Locations **

### Minimum configuration;

* Create 1 or more countries
    * Name, e.g. United Kingdom
    * ISO Code (2 letter), e.g. GB
    * Address format, e.g. for the UK use;
```
{OrderAddress.Company}
{OrderAddress.FirstName} {OrderAddress.LastName}
{OrderAddress.Address1}
{OrderAddress.Address2}
{OrderAddress.City}
{OrderAddress.State}
{OrderAddress.Zipcode}
{OrderAddress.Country}
```
* Create 1 or more states/counties per country
    * Name, e.g. Kent
    * Select the 'Active' check box
    * ISO Code, e.g. GB-KEN
    * Country, e.g. Select UK from the country drop down list
* Set 1 x country as default *(choose where you expect most of your customers will be located.)*

**Tip: If you only require one country, you should still set it as the default country.** 
If OShop Shipping and/or OShop VAT features are enabled, new customers will see a 'location selector' widget in the shopping cart. The country and state/county selected determine the shipping and taxes/VAT applicable. By setting a default country, you reduce the number of clicks the customer must make. This is because customers located in the default country are only required to select a state/county appropriate to the selected country.