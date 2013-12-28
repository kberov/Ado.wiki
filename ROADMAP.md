This is the list of major task that we plan to complete in order of priority.
This list is subject to constant change.

1. Establish [Lean Development practices](https://en.wikipedia.org/wiki/Lean_software_development) and
follow them strictly

1. Stabilize the Ado Core

 1. Finish the Build system based on Module::Build [Ado::Build](https://github.com/kberov/Ado/blob/master/lib/Ado/Build.pm) and [Ado::BuildPlugin](https://github.com/kberov/Ado/blob/master/lib/Ado/BuildPlugin.pm).

 1. Make sure we have descent/enough test coverage and agree on a minimum percentage.
 1. Keep Ado Core small - no unneeded functionality - **Everything is a plugin**.


1. Implement [Ado::Plugin::Mess](https://github.com/kberov/Ado-Plugin-Mess) and make sure it can be a reference implementation of an Ado::Plugin.

1. Implement in Ado Core an Ado::Command::generate::plugin so development of a plugin can be boosted as much as possible.