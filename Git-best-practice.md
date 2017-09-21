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

### Example 1
`commit 3114a97ba188895daff4a3d337b2c73855d4632d`

 `Author: [removed]`

  `Date:   Mon Jun 11 17:16:10 2012 +0100`

    `Update default policies for KVM guest PIT & RTC timers`

  `commit 573ada525b8a7384398a8d7d5f094f343555df56`

  `Author: [removed]`

  `Date:   Tue May 1 17:09:32 2012 +0100`

    `Add support for configuring libvirt VM clock and timers`

