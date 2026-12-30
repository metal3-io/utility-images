# Fake Ironic Python Agent

FakeIPA is a tool to help test ironic communication with IPA.

FakeIPA simulates the IPA by:

- Running an API server with the needed real IPA endpoint.
- Sending back fake inspection data when requested.
- Looking up the node and saving tokens.
- Heartbeating to Ironic API with several threads looping over a queue of fake
  agents.
- Faking the sync/async commands needed by ironic to inspect, clean and
  provision a node.

## Run FakeIPA

Dev-env provides an environment where we can test FakeIPA.
Check this PR for more details:
<https://github.com/metal3-io/metal3-dev-env/pull/1450>
