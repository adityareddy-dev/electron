# Issues In Electron

* [How to Contribute to Issues](#how-to-contribute-to-issues)
* [Asking for General Help](#asking-for-general-help)
* [Submitting a Bug Report](#submitting-a-bug-report)
* [Triaging a Bug Report](#triaging-a-bug-report)
* [Resolving a Bug Report](#resolving-a-bug-report)

## How to Contribute to Issues

For any issue, there are fundamentally three ways an individual can
contribute:

1. By opening the issue for discussion: If you believe that you have found
   a new bug in Electron, you should report it by creating a new issue in
   the [`electron/electron` issue tracker](https://github.com/electron/electron/issues).
2. By helping to triage the issue: You can do this either by providing
   assistive details (a reproducible test case that demonstrates a bug) or by
   providing suggestions to address the issue.
3. By helping to resolve the issue: This can be done by demonstrating
   that the issue is not a bug or is fixed; but more often, by opening
   a pull request that changes the source in `electron/electron` in a
   concrete and reviewable manner.

## Asking for General Help

[The Electron website](https://www.electronjs.org/community) has a
list of resources for getting programming help, reporting security issues,
contributing, and more. Please use the issue tracker for bugs only!

## Submitting a Bug Report

To submit a bug report:

When opening a new issue in the [`electron/electron` issue tracker](https://github.com/electron/electron/issues/new/choose), users
will be presented with a template that should be filled in.

If you believe that you have found a bug in Electron, please fill out the template
to the best of your ability.

The two most important pieces of information needed to evaluate the report are
a description of the bug and a simple test case to recreate it. It is easier to fix
a bug if it can be reproduced.

See [How to create a Minimal, Complete, and Verifiable example](https://stackoverflow.com/help/mcve).

### Why a minimal reproduction matters

Maintainers need to run your test case to observe the behavior, investigate its
cause, and verify a fix. A small, standalone example lets them spend that time on
the issue itself. It also ensures that you and the maintainers are investigating
the same behavior.

Reducing your app to a test case can help you find the cause yourself. For example,
removing a dependency might reveal that the behavior comes from that dependency
rather than Electron.

The team prioritizes reports with working reproductions. Reports without one may
be closed if maintainers cannot investigate them.

### Create a minimal reproduction

1. Start with a new fiddle in [Electron Fiddle](https://www.electronjs.org/fiddle).
2. Add only the code needed to trigger the issue. Include any required main,
   preload, and renderer code so the example runs on its own.
3. Remove unrelated dependencies, UI, and application logic. After each change,
   run the fiddle again to confirm that it still reproduces the issue.
4. Check the behavior with a [supported Electron version](../tutorial/electron-timelines.md#timeline).
   Note the version and operating system you used, and write the exact steps to
   trigger the issue, including the expected and actual results.
5. Publish the fiddle as a GitHub gist and put its link in the issue's
   **Testcase Gist URL** field. Verify that the published files contain everything
   needed to reproduce the behavior.

If the issue requires conditions that a fiddle cannot reproduce, explain those
conditions in **Additional Information**. Provide the smallest runnable project
and the commands needed to install, build, and run it. This helps maintainers evaluate the issue
without having to reconstruct your application's setup.

## Triaging a Bug Report

It's common for open issues to involve discussion. Some contributors may
have differing opinions, including whether the behavior is a bug or feature.
This discussion is part of the process and should be kept focused, helpful,
and professional.

Terse responses that provide neither additional context nor supporting detail
are not helpful or professional. To many, such responses are annoying and
unfriendly.

Contributors are encouraged to solve issues collaboratively and help one
another make progress. If you encounter an issue that you feel is invalid, or
which contains incorrect information, explain _why_ you feel that way with
additional supporting context, and be willing to be convinced that you may
be wrong. By doing so, we can often reach the correct outcome faster.

## Resolving a Bug Report

Most issues are resolved by opening a pull request. The process for opening and
reviewing a pull request is similar to that of opening and triaging issues, but
carries with it a necessary review and approval workflow that ensures that the
proposed changes meet the minimal quality and functional guidelines of the
Electron project.
