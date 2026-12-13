# AGENTS.md

Guidelines for AI coding agents (and humans) working on this repository.

## Project

CGI::ExceptionManager is a small, pure-Perl CPAN module that provides a
debug screen (stack trace with source context) and a `detach` mechanism
for CGI applications.

- `lib/CGI/ExceptionManager.pm` - main module (`run`, `detach`)
- `lib/CGI/ExceptionManager/StackTrace.pm` - stack trace and HTML rendering
- `t/` - test suite
- `xt/` - author tests

## Development

Install dependencies and run the tests:

    cpanm --installdeps .
    prove -l t

The minimum supported perl is 5.8.1 (see `cpanfile`); do not use newer
syntax or core features in `lib/`.

## Tests

- Do not rely on exact line numbers reported by `caller()` or on what
  happens to appear in the rendered source context. These vary between
  perl versions (see Perl/perl5#24876 and issue #3).
- Assert on the actual error message or on stable parts of the output.

## Pull requests

- Write PR titles, descriptions, commit messages and review comments in
  English.
- Keep each PR focused on a single change.
- Every PR must add an entry describing its change to `Changes`, under the
  `{{$NEXT}}` heading (Minilla replaces it with the version at release).
  Mention user-visible changes, test fixes and packaging/CI changes alike,
  and reference the issue/PR number where there is one.
- CI runs on GitHub Actions; make sure it passes.
