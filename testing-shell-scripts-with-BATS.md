# What is BATS

Stands for **B**ash **A**utomated **T**esting **S**ystem - fairly rudimentary
testing framework for sh / bash scripts.

# Setup (installation)

BATS operates as a submodule in a project; installation looks like:

```console
git submodule add https://git hub.com/bats-core/bats-assert.git
git submodule add test/test_helper/bats-assert
```

It is, therefore, possible to install it on a local system / shortcut to it -
but as it's a small library it makes as much sense for the project to carry
around the testing with it (or at least the submodule reference).

# How to use BATS

[Official documentation](https://bats-core.readthedocs.io/en/stable/index.html)
is pretty good. My loose understanding is that BATS is rudimentary - checking
for effects rather than affirming algorithms.

I would say that BATS can cover some of the testing but bash is necessarily part
of implementation - limiting the use of BATS.

Put another way - integration testing is going to do some of the work of testing
bash scripts. We want to be careful not to lean too much on bash scripts if we
can. However, having the option to test scripts is always going to be useful.

# Setup (actual tests)

```console
setup() {
  load 'test_helper/bats-support/load'
  load 'test_helper/bats-assert/load'

  DIR="$( cd "$( dirname "$BATS_TEST_FILENAME" )" >/dev/null 2>&1 && pwd )"

  PATH="$DIR/../:$PATH"
}
```

This will import the BATS code within the test file's context and establish the
base path of the project. Other prerequsites can be added here.

## Assertions

List of assertions for BATS:

- `assert`            - 'is true'
- `refute`            - 'is false'
- `assert_equal`      - evaluate equality
- `assert_not_equal`  - evaluate non-equality
- `assert_success`    - evaluate exit 0
- `assert_failure`    - evaluate exit code not 0

All the below have refute_ equivalents for negation, eg `refute_output`

- `assert_output`     - evaluate output context
- `assert_line`       - check output line[x] contains context
- `assert_regex`      - regex for param matching

## Example test

```
@test "can run our script" {
  run file_to_test.sh
  assert_output --partial "assert my file output includes this text"
}
```

## How to run

From root of project:

```console
./test/bats/bin/bats test/test.bats
```

(That is, pass the test file to the bats runtime - an alias is easy as well, eg
`alias bats="~/waterlogged-prototype/test/bats/bin/bats")

# BATS special variables

BATS includes a few special, perhaps magical, variables - such as
`$BATS\_TEST\_FILENAME`. These are explained [https://bats-core.readthedocs.io/en/stable/writing-tests.html#special-variables](here)


