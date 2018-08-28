_This is a work in progress. Do **not** start implementing anything without discussing with @knolleary first_

This feature will allow individual instances of a subflow to be customised. This increases the reusability of subflows.

For example, a subflow that makes an HTTP Request and processes the response in some common way. Each instance of the subflow may want to call a slightly different HTTP URL.

This design needs to cover:

 - how a subflow identifies what properties can be customised
 - how the nodes within the subflow can use the customised properties
 - how an subflow instance node provides custom values to those properities

This will also feed into [[Design: Subflow Node modules]].