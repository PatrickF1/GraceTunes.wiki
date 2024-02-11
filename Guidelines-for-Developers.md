## Code quality
* Try to follow these style guides. This reduces the friction of working together and helps to eliminate bugs.
  * https://github.com/styleguide/ruby (skip obscure parts)
  * https://github.com/bbatsov/rails-style-guide
  * https://en.bem.info/methodology/quick-start/ (for CSS)
* Consult the official Rails documentation when unclear on the proper usage or the purpose of the many parts of Rails.
  * http://guides.rubyonrails.org/v7.1/
  * We are on Rails 5 so don’t read the docs from other versions.
* Obscure pieces of code and lengthy functions should be commented.
* Test-driven development is mandatory, though if something is really difficult to test it’s okay to skip tests (up to discretion of code-reviewers). We are using MiniTest.
  * http://guides.rubyonrails.org/testing.html#rails-meets-minitest
* Use a linter (TBD)

## API design
Follow [these principles](https://github.com/stickfigure/blog/wiki/How-to-(and-how-not-to)-design-REST-APIs).