<img src="https://greenkeytech.com/wp-content/uploads/2019/02/gk_logo_colorlight.png" width="200" />

# Included Entities
Discovery comes with the following entity definitions included:

## Generic Entities
|Symbol name|Explanation|Examples|Default Formatting|
|----|----|----|----|
|`@num`| Numbers | "one", "thousand", "million" |`text2int`|
|`@letter`| Individual letters | "a", "b", "alpha", "bravo"|`alphaToA`|
|`@num_ord`| Ordinal numbers | "first", "second"|`text2int`|
|`@num_plural"`| Plural numbers | "ones", "thousands"|`text2int`|
|`@time_month`| Calendar months | "January", "February"|none|
|`@time_day`| Days of the week |"Monday", "Tuesday"|none|
|`@time_week`| Week words |"week", "weeks"|none|
|`@_integer`| Integer | "1", "10", "5968" |none|
|`@_percent`| Percentage | "3%", "+50.5%", ".4%" |none|
|`@_decimal`| Decimal | "12;4", ".125", "+5.2" |none|
|`@_ordinal`| Ordinal numbers | "3rd", "24th", "21st" |none|
|`@_word_capscase`| Capitalized word | "Carluu", "San&disk", "Anyword" |none|
|`@_word_uppercase`| Uppercase word | "DNR", "PPC", SS&C" |none|
|`@_word_lowercase`| Lowercase word | "asurion", "anyword", "tdgcn"|none|
|`@_date_shorthand`| Shorthand alphanumeric form of dates | "mar19/jun19", "Dec22", "jan 18"|none|

## Financial Entities
|Symbol name|Explanation|Examples|Default Formatting|
|----|----|----|----|
|`@_tenor`| Length of time or date describing the maturity or duration of a financial instrument | "3y", "8mth", "10/11/12", "2OY30Y" |`10y11y12y`|
|`@_rate_index`| Length of time describing a rate index or coupon | "1's", "3s", "3m6m" |`3s6s`|
|`@_exchange` | Name of a financial exchange or exchange pair | "lch eurex", "CME", "osaka" |`LCH/EUREX`|
|`@_currency` | Currency | "USD", "sterling", "€" |`USD`|
|`@_currency_pair` | Currency pair | "sek chf", "GBP USD", "€/ster" |`EURUSD`|
|`@_size` | Quantity or size | "22lots", "2MM", "10yds" |`2M`|
|`@_direction` | Trade direction | "buy", "sell", pay" |`buy` or `sell`|
|`@_price` | Price or pair of prices | "6/8", "-9.5/", ".4/+0.3" |none|





# Included Formatting

Discovery comes with the following formatting included for the above entities:

|Symbol name|Explanation|Default Spacing|Example Input|Example Output
|----|----|----|----|----|
|`text2int`| Convert text numbers to numerals |No Spaces| "one three five" | 135 |
|`alphaToA `| Convert International Radiotelephony expressions to the alphabet. |Single space| "alpha bravo zulu"| "a b z"|
