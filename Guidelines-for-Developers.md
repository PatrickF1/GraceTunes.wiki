## Code quality
* Follow https://github.com/bbatsov/rails-style-guide
* Consult the official Rails documentation when unclear on the proper usage or the purpose of the many parts of Rails.
  * http://guides.rubyonrails.org/v7.1
* Obscure pieces of code and lengthy functions should be commented.
* Test-driven development is mandatory, though if something is really difficult to test it’s okay to skip tests (up to discretion of code-reviewers). We are using MiniTest.
  * http://guides.rubyonrails.org/testing.html#rails-meets-minitest
* Auto-correct with `rubocop -A` before committing
