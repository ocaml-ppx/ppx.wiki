Present at the meeting:

- Nathan Rebours (@NathanReb)
- Jérémie Dimino (@jeremiedimino)
- Carl Eastlund (@ceastlund)

## Current milestone

Completion date: 21/05/2020

The `ppx` library is based on `ppx_ast` rather than
`ppx_ast_deprecated`.

This is the high priority item as it is the main chocking point. Once
it is done, we can in parallel:

- add support for more OCaml versions
- improve the compiler side story, in particular regarding tests
- start porting ppx libraries to `ppx`

## Current plan

High-priority:

- Carl sorts out the code that depends on our copy of `Pprintast`
- Jérémie looks at removing the omp dependency in the driver
- Nathan finishes debugging the 4.08 migration bug and merges it

Medium priority:

- Nathan backports the location check once we have 4.08 support

Low priority:

- Nathan makes the driver blame the ppx rewriter that raised when
  catching an exception via a catch-all handler

## Meeting notes

Carl made a big pass on the `ppx` library to port it to the new
API. There are now just a few remaining links to the old world:

- some calls to our copy of `Pprintast`
- the driver which calls the `ocaml-migrate-parsetree` driver
  machinery

Our copy of `Pprintast` simply adds a few entry points. Carl is
planning to try and port `Pprintast` to the new API, but in the end
these entry point are only there for completeness of the
implementation it is quite likely that if we replace them by `assert
false` nothing will break.  Adding these upstream should be fine as
well.

For the driver, this parts is really spaghetti code due to the way all
these libraries evolved. Jérémie will take a stab at detangling the
code and removing the omp dependency.


Nathan made progress on testing the 4.07<->4.08 migrations, which we
expect will help find the bug blocking the 4.08 upgrade.

We discussed what tests people will have to write when modifying the
parsetree once the final system is in place. The experience should be
as smooth as possible so that modifying the `Parsetree` doesn't prove
to be overly difficult for people working on the compiler. We
mentioned the idea of a system where the developer modifying the
parsetree would just have to write code snippets that would be parsed
into parts of the Parsetree that changed, and the system would test
the migration functions and report if they are wrong.

For now though, we are focusing on porting the `ppx` library since
this will unblock all the downstream work on ppx rewriters.
