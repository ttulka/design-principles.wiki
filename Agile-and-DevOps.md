*Conway's Law*: Organizations which design systems are constrained to produce designs which are copies of the **communication** structures of there organizations.

*DevOps*: a working culture where all *product owner*, development, QA, IT operations and infosec work together.
DevOps model encourages the whole team to make decisions and overtake responsibility as whole (no levels as architects, seniors, juniors etc.).

*How people act and react is decisive, not the form of the organization.* (Mike Rother in Toyota Kata)

**Lead time**: starts when the request is made and ends when it is fulfilled.
**Process tome**: starts only when we begin to work on the request.

- In the absence of improvements, processes don't stay the same - due to chaos and entropy, processes actually degrade over time.

- Strategic goals should speak to where the company is going, and **how** it sees itself as best making its customers happy. May not include technology at all. 

A group called the DevOps team sitting between development and operations with the goal of moving faster and automating releases into production is an antipattern.

Heroic efforts are a sign of dysfunction. If you need them, something's seriously wrong.

## Lean Software Development
1. Eliminate waste (everything what doesn't add a value to the customer is waste).
1. Learning in small iterations.
1. Decide as late as possible.
1. Deliver as fast as possible.
1. Empower the team (don't see people as resources).
1. Build integrity in (refactoring).
1. See the whole (think big, act small, fail fast, learn rapidly).

## Learning Culture
*By removing blame, you remove fear; by removing fear, you enable honesty; and honesty enables prevention.* (Bethany Marci)
- When engineers make mistakes and feel safe when giving details about it, they are not only willing to be held accountable, they are also enthusiastic in helping the rest of the company avoid the same error in the future.
- DevOps must allow this sort of innovation and the resulting risks of people making mistakes.

- The most organizations rely on change approvals, the worse their IT performance in terms of both stability an throughput.
*Ask a programmer to review ten lines of code, he'll find ten issues. Ask him to do five hundred lines, and he'll say it looks good.* (Giray Özil)

1. What was your last step and what happened?
1. What did you learn?
1. What is you condition now?
1. What is your next target condition?
1. What obstacle are you working on now?
1. What your next step?
1. What is your expected outcome?
1. When can we check?

### Reserve 20 % for non-functional requirements and reducing technical debt
*When organizations do not pay their "20% tax", technical debt will increase to the point where an organization inevitably spends all of its cycles paying down the technical debt.*  (Marty Cagan)

*Paired programmers are 15% slower then two independent individual programmers, while "error-free" code increased from 70% to 85%. Since testing an debugging are often many times more costly than initial programming, this is an impressive result.* (Laurie Williams)

#### Game Day
Helps teams to simulate and rehearse accidents to give them the ability to practice. First, schedule a catastrophic event, such as the simulated destruction of an entire data center. Then give teams time to prepare, to eliminate all the single points of failure and to create the necessary monitoring procedures, failover procedures etc.

## #noprojects

Projects are decoupling delivery from value, because it's much simpler to measure an output than an outcome. 

- Projects provide an illusion of predictability.
- The requirements will not be completely known until after the users have used the finished product.

Project-management process is fundamentally designed to separate the work done from the business benefits. How many projects have you experienced that have claimed success (on time and on budget) but, after the project was closed and the project manager moved on, still failed to deliver the expected business benefits?

You are not in business to make money. That is not your purpose. If you’re focusing on making money, you’re not focusing on creating value for your customer. Making money is how you show that you are actually solving that need.

![Output vs Outcome](https://raw.githubusercontent.com/ttulka/blog-assets/master/output-outcome.png)

## The Agile Manifesto

- Individuals and interactions over processes and tools.
- Working software over comprehensive documentation.
- Customer collaboration over contract negotiation.
- Responding to change over following a plan.

1. *We value individuals and interactions over processes and tools.* That is, while processes and tools can help sustain a consistent level of output, motivated individuals and teams collaborating and working together are more creative and can produce higher quality work.
1. *We value working software over comprehensive documentation.* This means that while processes that support delivery are important, the team’s focus should be on delivering to the customer’s needs.
1. *We value customer collaboration over contract negotiation.* Written contracts are still important. However, you should be treating your customer as a partner, not as an opponent. The goal of an agile contract is to facilitate rather than protect, though it can do that as well.
1. *We value responding to change over following a plan.* Under agile, plans are useful as a guide, but adapting to your customer’s changing requirements brings greater business value to both you and your customer.

The main reason for the Agile movement is to **bring business and development together**.

Agile is to solve how to effectively organize a relatively _small_ group of programmers to be effective.

Even the first column points are more important than the second column points, it doesn't mean we should eliminate the latter whatsoever. For example, we still need *processes and tools* (2), but *individuals and interactions* (1) are more important.

### Modern agile methods

- Make People Awesome
- Make Safety a Prerequisite
- Experiment & Learn Rapidly
- Deliver Value Continuously

1. *Make People Awesome* - This includes the people who use, make, buy, sell or fund our products or services. We learn their context and pain points, what holds them back and what they aspire to achieve. 
1. *Make Safety a Prerequisite* - Safety is both a basic human need and a key to unlocking high performance. We actively make safety a prerequisite by establishing safety before engaging in any hazardous work. We protect people’s time, information, reputation, money, health and relationships.
1. *Experiment & Learn Rapidly* - We learn rapidly by experimenting frequently. We make our experiments “safe to fail” so we are not afraid to conduct more experiments.
1. *Deliver Value Continuously* - Delivering value continuously requires us to divide larger amounts of value into smaller pieces that may be delivered safely now rather than later.

Modern Agile tries to explain the agile principles to a non-technical members like customers.

#### What makes a good team (by Google)
- *Psychological safety*: Can we take risks on this team without feeling insecure or embarrassed?
- *Dependability*: Can we count on each other to do high quality work on time?
- *Structure & clarity*: Are goals, roles, and execution plans on our team clear?
- *Meaning of work*: Are we working on something that is personally important for each of us?
- *Impact of work*: Do we fundamentally believe that the work we’re doing matters?

### Heart of Agile
- *Collaborate* - closely with others to generate and develop better starting ideas. Communicate often to smooth transitions.
- *Deliver* - small probes initially to learn how the world really works. Expand deliveries as you learn to predict and influence outcomes.
- *Reflect* - periodically, along the way. Think about what you've learned in your collaboration and from your deliveries.
- *Improve* - the direction of your ideas, their technical implementation, and your internal processes.

## Scrum

Scrum can be and often is used in software development. However, Scrum itself has no software-focused elements. No software principles or practices. Scrum is defined that way. Scrum is trying to be a general way to develop products, not simply a software method.

Nothing in Scrum is designed for managing projects; rather, it is a product-development framework.

Scrum is no control tool.

Scrum doesn't tell people what to do, scrum teaches otherwise: explain what needs to be done, then stand back and let the people self-organize to do it.

The problem isn’t that Scrum isn’t a software development framework, though it isn’t. The problem might be that you’re not using Agile Software Development values and principles, or agile software development techniques to build software inside Scrum.

**User Story** is an abbreviated description of a feature, told from the point of view of a user.
- Refactoring, architecture, code cleanup are never a story.
- A story is always something that the business values.

**Story Points** are estimated _effort_, not estimated time.

**Velocity** means how many story points the programmers think they can complete.

**Definition of done**: acceptance tests pass.

_Software project is a marathon, not a sprint, nor a sequence of sprints_ (Uncle Bob)

### Seven principles of continuous innovation you must follow to succeed in the 21st century

1. delighting clients,
1. self-organizing teams,
1. client-driven iterations,
1. delivering value to clients every iteration,
1. radical transparency,
1. continuous self-improvement, and
1. interactive communication.

## Extreme Programming (XP)

- Stay aware. Adapt. Change.

Everything in software changes. The requirements change. The design changes. The business changes. The technology changes. The team changes. The problem isn't change, because change is going to happen; the problem, rather, is our inability to cope with change.

- The difference between what I think is valuable and what is really valuable creates waste.

What matters is not how any given person behaves as much as how the individuals behave as part of a team and as part of an organization.

Having a separate quality department sends the message that quality is exactly as important to engineering as marketing or sales. No one in engineering is responsible for quality. Someone else is. Putting QA as a separate department within the engineering organization also sends the message that engineering and quality are separate, parallel activities. Separating quality from engineering organizationally makes the job of the quality department punitive instead of constructive.

XP embraces five values to guide development: communication, simplicity, feedback, courage, and respect.

### Simplicity

"What is the simplest thing that could possibly work?"

Simplicity only makes sense in context. If I'm writing a parser with a team that understands parser generator, then using a parser generator is simple. 

The values are intended to balance and support each other. Improving communication helps achieve simplicity by eliminating unneeded or deferrable requirement from today's concerns.Achieving simplicity gives you that much less to communicate about.  

### Reflection

Good teams don't just do their work, they think about *how* they are working and *why* they are working. They analyze why they succeeded or failed. They don't try to hide their mistakes, but expose them and learn from them.

## Testing

If it's hard to write a test, it's a signal that you have a design problem, not a testing problem. Loosely coupled, highly cohesive code is easy to test.

### Ideal Testing Pyramid
1. Manual testing
2. Automated GUI tests
3. Automated API tests
4. Automated integration tests
5. Automated component tests
6. Automated unit tests

## Documentation
- Instead of putting the expertise into Word documents, transform these documented standards and processes, which encompass the sum of the organization learnings and knowledge, into an **executable** form that makes them easier to reuse.
- Ensuring that each library has significant amounts of automated tests included means the library becomes *self-documenting* and shows other engineers how to use it.

## References
- Gene Kim, John Willis, Patrick Debois, Jez Humble: The DevOPS Handbook
- Michael T. Nyguard - Release it! (2nd edition)
- Evan Leybourn, Shane Hastie: #noprojects - A Culture of Continuous Value
- Kent Beck: Extreme Programming Explained
- Rober C. Martin: Clean Agile - Back to Basics
- https://www.scrumguides.org
- https://agilemanifesto.org
- http://modernagile.org
- https://heartofagile.com
- The five keys to a successful Google team: https://rework.withgoogle.com/blog/five-keys-to-a-successful-google-team/
- Frankenbuilds; if Agile is so good, why are our Products so bad? https://m.youtube.com/watch?v=2JNXx8VdbAE
- Dark Scrum: https://ronjeffries.com/articles/016-09ff/defense/
- Building Trust: https://www.estherderby.com/six-ways-to-build-trust/
- Daily Scrum Tips: https://medium.com/serious-scrum/10-tips-to-improve-your-daily-scrum-f3d66946a487
- Heroic Effort (Tweet): https://twitter.com/allenholub/status/1193244861094338560
- Trust People (Tweet): https://twitter.com/allenholub/status/1187444433957949440
- PO is not a manager (Tweet): https://twitter.com/allenholub/status/1184977561685618694
- Daily Scrum (Tweet): https://twitter.com/allenholub/status/1182365961849958401
- Agile hopes (Tweet): https://twitter.com/unclebobmartin/status/1178280059783786496
- Fulltime Scrum Master (Tweet): https://twitter.com/allenholub/status/1203463120213217281 
- No Refinement in Scrum (Tweet): https://twitter.com/allenholub/status/1211374562820014080
- On Jira (Tweet): https://twitter.com/allenholub/status/1220804107331624963
- On Standups (Tweet): https://twitter.com/allenholub/status/1245492483938635777
- [Security is part of Story (Tweet)](https://twitter.com/allenholub/status/1264681987010203650)
- [Git Vizualized](https://dev.to/lydiahallie/cs-visualized-useful-git-commands-37p1)