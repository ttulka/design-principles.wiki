*1. Make it work, 2. Make it right, 3. Make it fast, 4. Make it cheap.* (Kent Beck)

- Before a solution can be found, the source of the problem has to be identified.
- A method should take as a parameter exactly the same format (datatype) as it uses.
- Use `RuntimeException` only. 
- Create domain-specific exceptions to give a hint to a user of the service.
- Don't use the same code (a method) if it doesn't belong to the same use case (it's better to violate DRY here).
- *Events* (sender doesn't expect anything particular to happen) vs *Commands* (sender expects something particular to happen) - naming semantic is different here and it's important to be consistent in the system.
- **Tell, Don't Ask** - as the caller, you should not be making decisions based on the state of the called object that result in you then changing the state of the object. The logic you are implementing is probably the called object’s responsibility, not yours. For you to make decisions outside the object violates its encapsulation.
- **You Ain’t ’Gonna Need It** (YAGNI) - any behavior we add defensively is potentially wasted effort.

## References 
- https://pragprog.com/articles/tell-dont-ask
- Jez Humble: Continuous Delivery