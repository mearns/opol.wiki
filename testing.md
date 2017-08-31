# Testing

This page describes an overview of testing ideas.

## Unit Testing

The base of our testing pyramid, automated unit testing is done using the mocha
test runner, with tests specified in the `test/unit/` directory. The npm `test`
script runs these unit tests, along with code coverage analysis and minimum
threshold enforcement.

Units are typically defined at the function level, grouped at the module level.
Mocking is pretty common at this level to isolate units (though architectural
patterns like dependency inversion are often preferable to explicit mocking).

We don't need to waste our time trying to maintain a 100% level of code coverage.
Sooner or later we're going to land on something that just isn't reasonable to test
at this level and we're going to slip down from 100%. Additionally, 100% coverage
is always a lie: your tests may exercise every single branch and expression, but
that doesn't mean it's making appropriate assertions to actual "cover" them.
(We use mutation testing to gain some better confidence on that actual coverage
of our tests).

Something that can be easily covered in a meaningful way should be. Things that
take a good bit of effort are worth some consideration. Remember, not every test
is a good test: more tests mean more code, means more surface for bugs, even if
they aren't application bugs. But a bad test case could give us undue confidence
in our application (test that provide no real coverage but are non-the-less
counted as coverage), could mask bugs in the code under test (tests with logic
flaws that lead to false positives), or could even impact other tests, leading to
a broken test suite, additional false confidence, or false positives (by corrupting
a shared testing environment or introducing race conditions).

Things to consider when deciding how important it is to test a code path are:
1.  How easy would it be to accidentally break the code? (e.g., subtle but critical
    logic, especially logic that is easily misunderstood, is easy to break. Code
    that is simple and straightforward is less likely to be broken)
2.  How hard would it be to detect such a break during a peer code review?
3.  How obvious would the break be? (e.g., if we're likely to notice it as soon
    as we try to do even a basic task with the application, then it's less likely
    for such a bug to make it very far)
4.  How critical would such a break be?

These things should factor in when deciding whether or not a piece of code needs
unit testing, along with similar questions as to how complex and fragile a test
would be in order to cover it effectively.

## Feature Testing

This is the next level up for the testing pyramid. This runs against the transpiled
code, but still in-repo. Test cases typically execute the application on the command
line in a child process, and capture the output. It leverages the mocha test runner,
but test-cases are higher level than unit tests. Assertions are usually around the
output of the command (and/or the exit code), and the state of the filesystem after
it completes.

Test cases at this level should be pretty tightly focused around a small subset of
features, but cover that feature end-to-end (i.e., from command invocation to command
completion).

## System Testing

For this project, system testing means actually installing the package, fully built out,
in a clean environment, and running tests against it. This is the next layer up
from feature testing, and the volume of these tests will be significantly smaller
because most of the coverage would already be provided by feature testing.

The purpose of system testing would primarily be around making sure that our build
and installation is working as expected, e.g., making sure that all required dependencies
are included.

Going back to our questions from the unit testing section on whether or not a code path is
worth covering, most of what we would be testing here would be obvious during manual
use of the application. However, they are also generally critical failures and could
be pretty easy, so it's worth having some basic sanity tests here.

At present, we don't have a framework for system testing setup. Most likely, it would
involve using `npm` to package up the repo the same as it would to publish it, copying
this into a clean docker container along with the test code. Or, adding some kind of
instrumentation to the container so that the test code could be run outside of the
container and still invoke the application and inspect the results.


