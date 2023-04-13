## Motivation
Why do we want lint configurations? This helps us streamline the PR review process. There are sometimes less impactful debates in PRs related to style preferences for `fmt.Printf("%s", "...")`, `log.Printf("%s", "...")` and/or names of functions, EOF file extra line, spaces after double slashes etc... The list goes on... Once the configurations are determined, there are less debates about style preferences relates to some of the topics mentioned. When we review your PR(s), we will essently fly through much faster and give you feedback much quicker because we don't have to look for typos, how you name your functions, and/or if you included tests. The team can focus all their time on looking at the skelton design of your code and can give you much more meaningful feedback.therapeutics now.

The config/settings are located in this file: [vertgenlab/gonomics/.golangci.yml](https://github.com/vertgenlab/gonomics/blob/main/.golangci.yml#L1-L15):
```yml
run:
  concurrency: 4
  issues-exit-code: 1

linters-settings:
  tenv:
    # The option `all` will run against whole test files (`_test.go`) regardless of method/function signatures.
    # Otherwise, only methods that take `*testing.T`, `*testing.B`, and `testing.TB` as arguments are checked.
    # Default: false
    all: true

  misspell:
    locale: US

linters:
  disable-all: true
  fast: false
  enable:
    - decorder
    - gci
    - godot
    - gofmt
    - goimports
    - goprintffuncname
    - misspell
    - whitespace
```
To read a bit more about the general concept of lint, here are a few links to get the general idea:
- https://stackoverflow.com/questions/8503559/what-is-linting
- https://golangci-lint.run/
- https://www.freecodecamp.org/news/what-is-linting-and-how-can-it-save-you-time/
