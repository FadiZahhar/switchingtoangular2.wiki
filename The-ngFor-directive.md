## you can find the sample code of ngfor on the app/ch4/ng-for.

The ngFor directive is a directive that allows us to loop over a collection of items and
does exactly what ng-repeat does in AngularJS 1.x, but it brings some extra semantics.
Note that the ngForOf attribute is surrounded by brackets. At first, these brackets
might seem like invalid HTML. However, according to the HTML specification,
their use is permitted in attribute names. The only thing the W3C validator is going
to complain about is the fact that the template element doesn't own such attributes;
however, browsers won't have problems processing the markup.
The semantics behind these brackets is that the value of the attribute surrounded by
them is an expression, which needs to be evaluated.
