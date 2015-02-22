When a new version of Symphony is released, a zip package is made available on [getsymphony.com](Symphony) to allow new (and existing) users to get up to speed quickly and easily.

Part of this process also involves generating the new documentation.

Presently, both these processes are done using a handy [shell script](https://gist.github.com/brendo/4b315ce5a1f55d4e9675).

```bash package.sh -zdv {git tag}``` will create a folder with the name of the given tag, checkout the [`bundle`](https://github.com/symphonycms/symphony-2/tree/bundle) branch of Symphony and pull in the latest from the [workspace](https://github.com/symphonycms/workspace) `master` branch. The `z` flag will generate the zip, labelling it as `symphony-{git-tag}.zip`, while the `d` flag will generate [the documentation](https://github.com/symphonycms/symphony-2/wiki/Creating-API-Documentation) so it can be uploaded to the Symphony site.
