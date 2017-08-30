# Workflow

This page describes how work items are typically created and picked up.

## Overview of Workflow

Find unassigned tickets in the Priority Queue column of the ["development"](https://github.com/mearns/opol/projects/1)
Kan Ban board. Tickets closer to the top are considered higher priority to complete.
Create a branch named like `ticket/<ticketnum>-<short-description>` and do your work on that branch.
If you don't have write access to the project, you can simply fork the repo and do your work in your
fork.

When you believe the work is done, submit a pull request for it. Your changes will be reviewed for correctness,
effectiveness, appropriateness, quality, style, code coverage, etc. If your change is approved and passes
appropriate testing (automatic, manual if appropriate), it will be merged into master.

## Ticket Creation

We can partition issues for the system into two types: roadmap items and non-roadmap
items. A roadmap item comes from the breakdown of work associated with the project
roadmap as described in [[project-management-overview]] (the roadmap is detailed
in [[roadmap]]). Non-roadmap items include things like bug reports and community
feature requests.

## Ticket Flow

Tickets are currently being managed/tracked in the github ["development"](https://github.com/mearns/opol/projects/1)
Project. We use a pull model on this Kanban board, where work is left unassigned in
a column to indicate that it is _done_ in that column and ready to be pulled into
the next column when someone is ready to work on it. When you're ready to work on
a ticket, pull it into the next column and assign it to yourself. When the work for
that column is done, unassign it.

If a ticket needs to move backward, it is _pushed_ back to the appropriate column. If
there is a specific person who should be working on it, it can be assigned to them in the
column representing the work that needs to be done, along with a comment explaining what rework
is required. Otherwise it should be moved to the _previous_ column and left _unassigned_ for anyone
to pick up. Comments on the ticket should provide any necessary context for whoever is going to pick
it up again. Often, it will be assigned back to the person who originally did the work in that column.

The columns are as follows:
*   Undefined - skeleton tickets are created here and left unassigned. Tickets should not generally
    be assigned in this column.
*   Definition - assigned tickets in this column indicate that the assignee is in the process
    of defining the ticket. Unassigned means it is fully defined.
*   Approval - assigned tickets in this column mean the person is working on a decision of whether
    or not the ticket should actually be done, at some point. If more information is needed, or
    other changes, it can be pushed back to the definition phase (assigned in Definition, or unassigned
    in Undefined).
*   Priority Queue - tickets here are approved for relatively short term work and are order according
    to project priorities, with the highest priority at the top. Tickets here are typically
    unassigned to indicate anyone can pick it up.
*   Execution - tickets are pulled here when you are ready to work on them, assigned to yourself.
    When the work is complete and ready to be reviewed, unassign the ticket in this column.
*   Review - tickets are pulled where when you're ready to review the work. Unassign when the review
    is complete with a successful outcome, ready to be tested. If the review is not approved,
    it can be pushed back to the Execution stage.
*   Test - tickets are pulled here when they are ready to be tested. If there is manual testing to be done,
    or if you're taking the lead on making sure it passes automated testing, assign it to yourself here.
    If testing is successful, unassign it. Otherwise, push it back to the Execution stage to be fixed.
    Since automated testing is done on branches, acceptance of the merge request doesn't happen until the
    end of this stage.
*   Release - tickets are pulled here when someone is releasing them. Most tickets should need any active
    work to release them, the CI will release them once they are in master. If for some reason this is
    not the case, active steps can be done here. Once the ticket is released, the ticket can be _pushed_
    unassigned into Released.
*   Released - Tickets are already released. This is basically just a collection of tickets waiting to be
    removed from the board, there's no additional work to be done on these.
