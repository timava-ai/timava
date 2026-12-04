# Open questions

TimAVA is at the stage of ideas and questions. Nothing is built yet. These are the questions the project needs answered first, all on the open side: the formats, the checker, how the project is run, and what people would use it for. How a proof is made is outside the open repository, so it is not asked here.

Discuss any of them in [Discussions](https://github.com/timava-ai/timava/discussions). An answer that changes what TimAVA is becomes a written proposal (see [CONTRIBUTING](CONTRIBUTING.md)). Several will also be open as issues labelled `good first issue` or `help wanted`.

## The formats

1. **What does a receipt need to say?** The vision names three things: which model ran, on which machine, and when. What else belongs in a receipt, and what must stay out of it?
2. **How is a model named?** What would let a buyer tell one model, and one version of it, from another?
3. **How is a machine named?** A receipt says which machine did the work. How can it do that, and what, if anything, would a data centre want kept out of it?
4. **How is a time written?** What precision, which time scale, and how does a person reading a receipt see how exact its time is?
5. **How do the formats change over time?** A receipt written today should still check after the formats move on. How are versions numbered, and what does a checker do with a version it does not know?
6. **How is a receipt written down?** Text a person can read, a compact form for small devices, or both? What do existing open formats already do well?
7. **What must the public proof never hold?** The vision says it will not contain the prompt or the data. What else could point to a customer, and how is it kept out?

## The checker

8. **What should the checker tell a person?** Is a plain yes or no enough? What does someone need to see to trust the answer, and to understand a refusal?
9. **What does checking on a phone need?** How small must the checker be, can it work offline, and can it work with no account?
10. **What does an authorised auditor see?** For a private job, an authorised auditor checks the receipt. What should that check show, and what should it still leave out?
11. **How do two checkers agree?** Anyone will be able to write a checker. What shared test cases would show that two of them give the same answer on the same receipt?

## How the project is run

12. **What does a working group need to start?** How many members, how a lead is chosen, and what a group writes down about its own scope.
13. **When is a proposal ready for a decision?** Discussion runs for at least fourteen days. What else should be true before the stewards decide?
14. **What would make a neutral foundation real?** How many members, of which kinds, before a foundation holding the open rules and the name is worth forming?

## What people would use it for

15. **Checking a bill.** What does a buyer of AI computing need to see on a receipt to check a bill?
16. **Noticing a swapped model.** If a cheaper model were swapped in for the one paid for, what would the buyer need in front of them to notice?
17. **An auditor's record.** What do auditors of AI systems need from a record of past work?
18. **When a model was trained.** What would a model trainer want to show about training, and to whom?
19. **Beyond AI.** Camera frames and sensor readings are next in the vision, then human work. Which of these is the best first case, and what would its receipt need to say?
