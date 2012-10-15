Query parameters occur at the end of a URL. The start of the query string (which is composed of query parameters) begins with a question mark "?". Query parameters are key-value pairs (key=value). Parameters are separated by an ampersand "&".

## uri

Absolute path to an OpenDAP dataset. A non-null value for the “uid” slug will result in this value(s) being overwritten.

> ...?uri=http://some.dataset...  
> ...?uri=http://some.dataset|http://some.other.dataset...  

## calc

The calculations to perform on the extracted variables. In the case of a multivariate calculation, the variables used in the calculation must be part of the request.

The syntax for parameterizing a calculation request is a bit unintuitive, but is required to achieve well-form URLs across multiple browsers. Some common characteristics shared across calculation requests are:

* Calculations are selected using a key. The function must then be given a user-provided name using the tilda "~".
* Multiple calculations are separated using the bar "|". If multiple variables are requested, the operation is performed on the data subset for each variable.
* Functions that take arguments use the keyword syntax. Multiple arguments are separated using the exclamation point "!".

Some examples function calls are below.

Simple function calls:
> ?calc=min~my_min  
> ?calc=min~my_min|max~my_max  

Function call with arguments:
> ?calc=between~between_5_10!lower~5!upper~10  
> ?calc=between~between_5_10!lower~5!upper~10|gte~gte_10!threshold~10  

## calc_grouping

Temporal aggregation to use during calculation. Data is split into groups on the time dimension using the combination of provided grouping parameters. Currently, any combination of year, month, and day may be provided. If no grouping is provided, it will default to "day".

> ?calc_grouping=month  
> ?calc_grouping=month|year  

## calc_raw

Depending on the setting of the "aggregate" URL slug, data may be aggregated to a single value for a geometry. The "raw" data - the data prior to aggregation - is stored and may be used during calculation. The default setting is "true".

> ?calc_raw=true  
> ?calc_raw=false  



<str>|...
day
month
year
calc_raw=True → If raw or aggregated values should be used during the calculation. This parameter is not relevant if aggregate=False.
<bool>
calc → The calculations to perform on the extracted variables. In the case of a multivariate calculation, the variables used in the calculation must be part of the request.
<str>|...
Function definition always take the form:
<function name>~<output name>
Examples:
No Parameters:
median~my_median
With Parameters:
...-<argument name>~<argument value>-...
between~between5_10!lower~5!upper~10
Multivariate:
heat_index~heat_index!temp~tmp!rh~humidity
uri → Absolute path to an OpenDAP dataset. A parameters for the “uid” slug will result in this value(s) being overwritten.
<str>
<str>|...