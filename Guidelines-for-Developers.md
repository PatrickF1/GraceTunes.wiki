## Code quality
* Try to follow these style guides. This reduces the friction of working together and helps to eliminate bugs.
  * https://github.com/styleguide/ruby (skip obscure parts)
  * https://github.com/bbatsov/rails-style-guide
  * https://en.bem.info/methodology/quick-start/ (for CSS)
* Consult the official Rails documentation when unclear on the proper usage or the purpose of the many parts of Rails.
  * http://guides.rubyonrails.org/v5.1/
  * We are on Rails 5 so don’t read the docs from other versions.
* Obscure pieces of code and lengthy functions should be commented.
* Test-driven development is mandatory, though if something is really difficult to test it’s okay to skip tests (up to discretion of code-reviewers). We are using MiniTest.
* http://guides.rubyonrails.org/testing.html#rails-meets-minitest
* Consciously use good design patterns
* Use proper abstractions
* Follow the model-view-controller pattern

## Communication
* Write out product-level specs as they are developed and finalized on the associated Asana ticket.
* Everyone needs to update Asana when they make progress. Asana should be the source of truth for the state of the app.
* If you are blocked by someone, be sure to let that person know!
* Periodically push your work up to GitHub so others can look at it and know what to expect and give you guidance if you are off track.

## PR workflow
Follow the feature branch workflow. (https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)
* Create a new feature branch (start with your initials + "/" + a few words about the change, e.g. `pf/upload_ui`).
  * Always start from an up-to-date master branch (pull before you branch off your feature branch).
* Keep the PR focused on the primary feature/task/issue being addressed so that its scope is clear and it doesn't snowball on everyone.
* Everyone must designate a reviewers on their PR (use the Github request-a-review feature). 
  * Before a PR can be merged, it must be signed off by at least one of the reviewers.
* Always use squash and merge to merge a PR.

## Code-reviews
* Designated code-reviewers should try to give feedback as soon as possible.
* Stay on topic of the PR when giving feedback. If there's something unrelated to the PR, code-reviewers can point it out but the author does not have to address it in that PR.
* Code-reviewers should approve when they are satisfied with the code and the code meets the following requirements.
  * No glaring Ruby or Rails style violations.
  * Adequate tests, except for features testing is actually really hard or brittle, such as most front-end changes.
* When you are done addressing a round of feedback, add a quick comment in the PR saying so since Github does not always notify reviewers of new commits for you.

## Miscellaneous
* Commit messages should say what the commit does, so keep them in the present tense (e.g. “rename ___”, “fix bug __”, “change ___”).
* Commit messages should summarize the changes to a reasonable level of detail, not something like “addresses critiques” or “fix bug”.
* Don’t force push to the master branch! But it’s okay to force push to your own feature branches.

