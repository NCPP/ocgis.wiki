Query parameters occur at the end of a URL. The start of the query string (which is composed of query parameters) begins with a question mark "?". Query parameters are key-value pairs (key=value). Parameters are separated by an ampersand "&".

## uri

Absolute path to an OpenDAP dataset. A non-null value for the “uid” slug will result in this value(s) being overwritten.

> ...?uri=http://some.dataset...  
> ...?uri=http://some.dataset|http://some.other.dataset...  

## calc

The calculations to perform on the extracted variables. In the case of a multivariate calculation, the variables used in the calculation must be part of the request.



grouping=day → Temporal aggregation to use during calculation.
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
