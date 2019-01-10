## When to commit
### Atomic Approach
* Commit each fix or task as a separate change
* Only commit when a block of work is complete
* Joint commit for layout file, code behind file, and additional resources
* Only use Work In Progress commits in a private branch

### Benefits
* Easy to roll back without affecting other changes
* Easy to make other changes on the fly
* Easy to merge features to other branches

### Details and Explanation:
Developer Tip: Keep Your Commits “Atomic”: https://www.freshconsulting.com/atomic-commits/

## Typical Commit Types
Feature  
Documentation (Doc)  
Bug Fix (Fix)  
Refactor  
Style  
Test  
Chore  
Work in Progress (WIP)  
...

## Commit Message
### Guidelines
1. Separate subject from body with a blank line
2. Limit the subject line to 50 characters
3. Capitalize the subject line
4. Do not end the subject line with a period
5. Use the imperative mood in the subject line
6. Wrap the body at 72 characters
7. Use the body to explain what and why vs. how

### Commit Message Template
```text
[Type] Summarize changes in around 50 characters or less

More detailed explanatory text, if necessary. Wrap it to about 72
characters or so. In some contexts, the first line is treated as the
subject of the commit and the rest of the text as the body. The
blank line separating the summary from the body is critical (unless
you omit the body entirely); various tools like `log`, `shortlog`
and `rebase` can get confused if you run the two together.

Explain the problem that this commit is solving. Focus on why you
are making this change as opposed to how (the code explains that).
Are there side effects or other unintuitive consequences of this
change? Here's the place to explain them.

Further paragraphs come after blank lines.

 - Bullet points are okay, too

 - Typically a hyphen or asterisk is used for the bullet, preceded
   by a single space, with blank lines in between, but conventions
   vary here

If you use an issue tracker, put references to them at the bottom,
like this:

Resolves: #123
See also: #456, #789
```
### Details and Explanation:
How to Write a Git Commit Message: https://chris.beams.io/posts/git-commit/
