# buildx MCR 29.x Patchset

This branch carries the Mirantis patchset for buildx as a series of StGit
patches applied on top of upstream buildx, following the same fork-patch
pattern as ee-engine, ee-cli and containerd.

The `buildx` submodule points at upstream buildx
(https://github.com/docker/buildx), based on the `v0.37` branch. The Mirantis
patches live in the `patches/` directory and are managed with Stacked Git.

## Why the submodule is pinned at v0.37.1

The shipped tag is called `v0.37.2-m.2`, but it is **not** based on upstream
`v0.37.2`. Its first Mirantis commit (`aface93d0`) has upstream `v0.37.1`
(`0b265a9f6`) as its exact parent, and upstream's `v0.37.2` commit is not an
ancestor of the shipped tag at all. The pin therefore reads `v0.37.1`, and
applying the series reproduces the `v0.37.2-m.2` tree bit-for-bit, so this
branch changes no shipped binary.

Advancing the pin to upstream `v0.37.2` would pull in seven upstream commits —
including two `bake` entitlement fixes and an `x/crypto` bump that duplicates
patch 01 — and would change the shipped binary. That is separate work, not part
of this port.

## Install Stacked Git

Install Stacked Git (stgit) first. Don't install from downstream package
managers (don't apt-get install); the downstream version is super out of date.

Get the .deb package from the github.

## Run hack/import

Run `hack/import`, duh.

Note: on the first run it prints `error: StGit stack not initialized for branch
v0.37-m` and then succeeds. That comes from `stg branch --cleanup --force` on a
branch with no stack yet, and is harmless.

## Move into the buildx directory

Almost all of your work should be done in the `buildx` submodule. That's where
`stg` is going to be applicable. If you run `stg` commands at the top level,
it'll get weird.

Run `stg series`. You should see the patches to be applied. If you don't see
anything from `stg series` and the `patches/` directory contains patches,
you're working in the wrong place.

## Do some work

Do some work in the buildx directory. Change some code.

## Create a new patch

Do `stg new` (read the man page for the arguments) to create a new patch with
your changes. You do not need to commit changes.

If you need to update your patch, do `stg refresh`.

Keep patch names under about 30 characters. `stg import --stripname` truncates
longer names on a word boundary, which silently renames the patch on the next
import and makes the round-trip unstable.

## Export the patch

In the top-level, above the `buildx` submodule directory, do `hack/export` to
export your patch.

## Update the submodule base

To move the patchset onto a new upstream base, fetch in the submodule, check
out the new base commit, rebase the StGit series onto it, then run
`hack/stage-submodule-base` from the top level to stage the new submodule
commit without the applied patches.

Never `git add -A` at the top level: that stages the submodule at its *patched*
tip, which is a commit that exists only locally, and CI then fails at checkout.
