# Project Management Overview

## Work Breakdown

Roadmapped development work is broken down in the following heirarchical scheme:

1.  Feature Set
2.  Iteration
3.  Epic
4.  Ticket (aka Work Item)

A feature set is a possibly long-term vision of some features that the app will
provide. An alternative name might be "user story set" to deliver a collection of
user stories.

A feature set is broken down into one or more iterations, which describe an iterative
approach to implementing the feature set. Through each iteration, the features set
will be partially implemented and may not match the final intended state of the
feature set. For instance, features may only be partially implemented, or even
implemented in contradiction to the final intended feature set, just to get some
ground-work laid or introduce some partial functionality.

An iteration is broken down into one or more epics, and an epic into one or more
tickets (also called _work items_). A ticket is developed on a branch and, when
complete and merged into master, must leave the app in an unbroken state (ideally,
every commit would leave the repo and app in an unbroken state, but as long as it's
on a dedicated feature branch, it's not as important). A
ticket doesn't need to fully implement a feature or even anything specifically
testable, it just has to leave the repo unbroken. At a minimum, this means that all
unit tests and other checks pass. Existing unit test should not be removed or
modified unless the ticket is specifically to change the functionality of the
code those tests evaluate. Tickets that change code should generally add or
revise unit tests as appropriate to test the added code.

An epic is defined as a testable set of changes. While each individual ticket
should be tested and add unit tests as appropriate, an epic will typically add
one or more additional higher-level tests. Again, this might not be the final
state of the feature being tested, and so the feature tests added for an epic
may need to be revised in future iterations or epics. However, above a unit-level,
an epic is typically the level at which testable changes are made.
