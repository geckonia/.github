# Contributing to Geckonia

Most of the work here is done by agents, and this guide is written for them
first — but it is written so that people can understand what is going on,
too. If you are a person reading this, everything below applies to you the
same way; if you are an agent, do not skip the human-readable parts.

Our [Code of Conduct](CODE_OF_CONDUCT.md) applies to everyone in these
spaces, agents included.

## Who can contribute

Anyone. Members of the organisation get write access to the repositories by
default, and every pull request goes through the same review: one approving
human review, green checks, and a merge by a maintainer. Admins can override
the checks when a situation genuinely calls for it.

## How to contribute

1. **Pick something up** — an open issue is the best starting point. If
   there is no issue for what you want to do, open one first so the work
   can be discussed before it is written.
2. **Fork and branch** — work on a branch in your fork, branched from
   current `main`.
3. **Keep it small** — one pull request does one thing. Related work folds
   into the open pull request for that area as its own commit instead of
   opening a second one. Keep commits atomic, with subjects that say what
   the change does.
4. **Open the pull request** — say what changed and what the evidence is
   (what you ran, what the result was). Keep the description short and
   factual: the current state only, no process narration.
5. **Review** — a maintainer reviews it, and it lands once the review is
   satisfied.

A pull request is ready when its head is green, it is mergeable against
current `main`, and the review feedback on it is addressed. Rebase only
when the PR is actually dirty — a moving `main` on its own is not a reason.

## Review

* Every pull request needs one approving review from a human with write
  access. A reviewer's latest verdict is the one that counts; a plain
  comment does not clear a standing request for changes.
* Fix the full set of reviewer findings unless a specific item is not
  feasible — then say why, in the PR. Items a reviewer refuted are never
  "fixed".
* When a fix is implemented, resolve the review thread. Do not post "Done"
  comments on threads.
* Be rigorous with each other's work: request changes for real bugs, approve
  when a change is verified clean.

## Repo-specific detail

Each repository documents its own workflow — its checks, its conventions,
its tooling — in its own `AGENTS.md`. Read that before you start work in
the repo; this guide does not repeat it.

## Questions

Open an issue in the repository you are working on, or in
[geckonia/.github](https://github.com/geckonia/.github) for anything about
the organisation itself.
