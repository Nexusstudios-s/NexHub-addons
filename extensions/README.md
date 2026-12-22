# Extensions

Add-ons that change what NexHub does: a command, a page, a widget on a
game's page, a store of games, an intro video. NexHub runs each one in a
process of its own, sandboxed, and answers every request it makes only
after checking the permissions the user approved when installing it.

```text
entries/<id>.json   one entry per extension: owner, repository, its pinned package
index.json          the list NexHub reads (built from the entries; never edited by hand)
revoked.json        the kill switch: versions NexHub neither installs nor starts
```

To write one, see NexHub's guide
([docs/extension/extensions.md](https://github.com/Nexusstudios-s/NexHub-Code/blob/main/docs/extension/extensions.md))
and the examples in
[NexHub-addons-official-main](https://github.com/Nexusstudios-s/NexHub-addons-official-main/tree/main/extensions).
To list one here, see [CONTRIBUTING.md](../CONTRIBUTING.md).

## What the list says about each

Everything is read from the package itself (`scripts/kinds/extensions.py`,
as NexHub reads it): its name, version, description, the hosts it
reaches, the digest of its `[permissions]` (an update that asks for more is
noticed before it is downloaded) and a summary of what it can access with
its risk, shown in the gallery before installing. NexHub checks the whole
package again when it installs it.
