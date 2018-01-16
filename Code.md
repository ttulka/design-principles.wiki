*1. Make it work, 2. Make it right, 3. Make it fast, 4. Make it cheap.* (Kent Beck)

- A method should take as a parameter exactly the same format (datatype) as it uses.
- Use `RuntimeException` only. 
- Create domain-specific exceptions to give a hint to a user of the service.
- Don't use the same code (a method) if it doesn't belong to the same use case (it's better to violate DRY here).
- *Events* (sender doesn't expect anything particular to happen) vs *Commands* (sender expects something particular to happen) - naming semantic is different here and it's important to be consistent in the system.