*Design is how it works.* (Steve Jobs)

## Entity

## Value Object
-  If instances can be completely replaced, it points to the use of a value object rather than an entity.

## Aggregate

**Invariant** is a business rule then must always be consistent.

- A properly designed aggregate is one that can be modified in any way required by the business with its invariants completely consistent within a single transaction.
- A properly designed bounded context modifies only one aggregate instance per transaction.
- User interface should concentrate each request to execute a single command on just one aggregate instance.
- Aggregates are chiefly about consistency boundaries and not driven by a desire to design object graphs.
- Large cluster aggregate will never perform or scale well.

-  If instances can be completely replaced,
it points to the use of a value object rather than an
entity.

## References 
- Vaughn Vernon: Effective Aggregate Design
- https://lostechies.com/jimmybogard/2014/05/13/a-better-domain-events-pattern
- https://blog.jayway.com/2013/03/08/aggregates-event-sourcing-distilled
- https://blog.jayway.com/2013/06/20/dont-publish-domain-events-return-them