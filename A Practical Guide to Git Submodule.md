## Add a Submodule

```bash
git submodule add <repo_url> [<path>]
```

Running this command will:

* clone `<repo_url>` into `<path>` , but separate its `.git` folder (see [below](#Change-Settings-of-Submodules) )
* add submodule infomation into `.gitmodules`
* register submodule in `.git/modules/path/to/submodule` (where the `.git` folder is actually in)
* register submodule in `.git/config` (do a `git submodule init` )
* stage `.gitmodules` and the submodule folder

This clone will be a very full clone, which means not so many configs can play a role.

## Change Settings of Submodules

There're two paths available:

* `/path/to/submodule` (recommended)
* `.git/modules/path/to/submodule` (the actual path of the `.git` folder)

Change working directory into one of them, then any git commands will apply to the submodule. For the first path, if is not been cloned, commands would still apply to the top-level repository. It is recommended to open a new terminal tab/window for changes within a submodule.

What can do in a submodule:

* pull upstream changes
* setup sparse checkout

What can NOT do (or not be recommended) in a submodule:

* change branch (use `git submodule set-branch` instead)
* change remote info (use `git submodule set-url` instead)

## Pull Upstream Changes

Two ways:

* `git submodule update --remote [<path>]`
* OR: `git pull` in the submodule

Pulling upstream will also update the recorded hashes. Don't forget to commit this action.

## Clone a Repository With Its Submodules

If is a first-time clone:

```bash
git clone --recursive <...>
```

If is an existing repository:

```bash
git submodule update --init
```

## Remove a Submodule From Current Repository

According to [this answer](https://stackoverflow.com/a/16162000/12509229) :

1. `git submodule deinit /path/to/submodule` : unregister submodule from `.git/config`
2. remove `.git/modules/path/to/submodule` manually
3. `git rm /path/to/submodule` : remove submodule folder, unregister from `.gitmodules` and stage changes

## Submodule Command Explanation

[Full Documentation](https://git-scm.com/docs/git-submodule) | [Example Usage](https://git-scm.com/book/en/v2/Git-Tools-Submodules)

### `git submodule -h`

List all sub-commands.

### `git submodule`

Same as `git submodule status` without parameters.

### `git submodule status`

List all submodules with paths and recorded hashes. Hashes may have a prefix:

* `-` : not initialized. An `init` or `update --init` is wanted
* `+` : currently checked out hash differs from the recorded one. An `update` is wanted

### `git submodule add`

Add a new submodule. See [above](#Add-a-Submodule) .

### `git submodule init/deinit`

(Un)register a submodule. "Registered" means "active". `update` and other sub-commands will only apply to active submodules.

### `git submodule update`

Checkout the recorded hash of submodules. Some options:

* `--init` : shorthand of `init` then `update`
* `--remote` : pull upstream and update recorded hashes. See [above](#Pull-Upstream-Changes)
* `--recursive` : `update` all nested submodules

### `git submodule foreach <command>`

Run `<command>` within each submodule. Example: `git submodule foreach git pull` .
