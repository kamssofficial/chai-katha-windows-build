# Chai Katha Windows build

CI that builds the Chai Katha Windows counter from the private source repo
`kamssofficial/chai-katha-native` and leaves the result as a draft release in this repo.

Nothing of the shop's is in here: no menu, no prices, no data. The source is read with a read-only
deploy key that is valid for that one repo and nothing else, and is not copied here. The shop name
and address the click test prints come from the private checkout, not from this repo.

The proofs run exactly as they do in the private workflow: self-tests, the installer, a click test
on a real Windows desktop, the update guards, the scroll and perf checks, and the printed bill
rendered from its own bytes. A build that fails any of them drafts nothing.

A draft is offered to nobody. The counter's updater reads
`kamssofficial/chai-katha-counter-native/releases/latest`, and a draft is not part of that. Moving
a build to the shop's download repo is done by hand after the draft has been looked at.

Run it from the Actions tab: the version to build and the commit in the source repo.
