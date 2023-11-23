## Add a Submodule

```bash
git submodule add <repo_url> <path>
```

Running this command will:

* clone `<repo_url>` into `<path>` , but separate its `.git` folder (see [below](#Change-Settings-of-Submodules) )
* add submodule infomation into `.gitmodules`
* register submodule in `.git/modules/path/to/submodule` (where the `.git` folder is actually in)
* register submodule in `.git/config` (do a `git submodule init` )
* stage `.gitmodules` and the submodule folder

This clone will be a very full clone, which means not so many configs can play a role.

## Change Settings of Submodules

Since there's no `.git` folder inside the submodule path, running any git command will apply to the root repo. To actually run git command in submodules, change working directory to `.git/modules/path/to/submodule` . It is recommanded to open a new terminal tab/window to do this thing.

What can do on a submodule:

* change branch/remote/...
* setup sparse checkout

## Remove a Submodule From Current Repository

According to [this answer](https://stackoverflow.com/a/16162000/12509229) :

1. `git submodule deinit /path/to/submodule` : unregister submodule from `.git/config`
2. remove `.git/modules/path/to/submodule` manually
3. `git rm /path/to/submodule` : remove submodule folder, unregister from `.gitmodules` and stage changes

## Pull Upstream Changes

TBD

## Submodule Commands Explanation

TBD
