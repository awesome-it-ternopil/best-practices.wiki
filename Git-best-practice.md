# Contents:
1. Commit best practice
2. Branch in the projects

# Basic Rules of Committing
## Commit often
Committing often keeps your commits small and, again, helps you commit only related changes. Moreover, it allows you to share your code more frequently with others. That way it‘s easier for everyone to integrate changes regularly and avoid having merge conflicts. Having few large commits and sharing them rarely, in contrast, makes it hard to solve conflicts.
## Don't commit half-done work
You must commit the code only after it is completed.This does not mean that you must complete a full feature before committing. On the contrary: divide the implementation of feature into logical fragments and remember what to do before and often. But don‘t commit just to have something in the repository before leaving the office at the end of the day.

## Test your code before you commit
Test it thoroughly to make sure it really is completed and has no side effects (as far as one can tell).

## Write Good Commit Messages
Begin your message with a short summary of your changes (up to 50 characters as a guideline). Separate it from the following body by including a blank line. The body of your message should provide detailed answers to the following questions: – What was the motivation for the change? – How does it differ from the previous implementation? 

### Example 1  (no description, only summary)
`commit 3114a97ba188895daff4a3d337b2c73855d4632d`

 `Author: [removed]`

  `Date:   Mon Jun 11 17:16:10 2012 +0100`

    `Update default policies for KVM guest PIT & RTC timers`


### Example 2 (description as bullet points)
`commit ae878fc8b9761d099a4145617e4a48cbeb390623` 

  `Author: [removed]`

  `Date:   Fri Jun 1 01:44:02 2012 +0000`


    `Refactor libvirt create calls`


     `- Minimize duplicated code for create`


     `- Make wait_for_destroy happen on shutdown instead of undefine`


     `- Allow for destruction of an instance while leaving the domain`
