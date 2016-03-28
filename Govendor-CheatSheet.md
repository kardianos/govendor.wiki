
# [Govendor](https://github.com/kardianos/govendor) Cheat Sheet

This document provides as much as possible an extensively lists of quick reference to using govendor to manage vendoring within the package and helps you to remove all the fluffs while using the full power of govendor.

----------

### Important Detail
When adding packages using the `add` or `update` commands adds dependency files from your $GOPATH/src
directory. `govendor` fetches code from remotes using GIT, Mercurial, Bazaar, or SVN as necessary when the `fetch` command is used.

----------

### Go 1.5 Vendor Flag
Using govendor with go1.5 runtime requires setting the vendor experiment flag to be 
enabled to have govendor function as appropriately with respective to your underline command line shell or environment.

```bash
export GO15VENDOREXPERIMENT=1
```

----------

#### Import Path Filters Arguments
Import path filters in govendor provide a means of filtering import paths in commands that support them, allowing more fine grained control of package path being vendored

e.g

-    Match individual giving package path:

```bash
github.com/user/supercool
github.com/user/supercool/anotherpkg
```

  - Match on any existing Go package that the project uses with top level name "supercool"
```
github.com/user/supercool/...
```

-     Match the package "supercool" and also copy all sub-folders.
		*Will copy non-Go files and Go packages that aren't used.*
```
github.com/user/supercool/^
```

----------

#### Status Arguments
Govendor supports specific status arguments that allows control of package imports and also which packages gets affected by commands issued. This status are specific to commands that respect them. 
			
*Each status has a shorthand that uses its first initial letters.*

Each will be display in a format: `command/shorthand - [Description]`

```
external/e - package does not share root path
```

```
vendor/v - vendor folder; copied locally
```

```
unused/u - the package has been copied locally, but isn't used
```

```
local/l - shares the root path and is not a vendor package
```

```
missing/m - referenced but not found in GOROOT or GOPATH
```

```
std/st - standard library package
```

```
program/pr - package is a main package
```

```
outside - external + missing
```

```
all - all of the above status
```
----------


### Setting up Govendor with a new Go project

```bash
govendor init
```

### Add all import parts into Govendor
 
 Using the `+external`, govendor searches for all external projects, adding them and their corresponding dependencies into the govendor vendor json lists.
	
```bash
govendor add +external
```

### `BETA` Fetching specific packages or revisions
 The `fetch` commands provides added flexibility to add or update packages using remote repositories. It allows adding/updating for specific revision of these packages if desired
- Fetch package and its subpackages to the lastest upstream
```bash
govendor fetch -tree github.com/ardanlabs/kit
```

- Update a package to the lastest upstream
```bash
govendor fetch github.com/ardanlabs/kit
```

- Update a package over insecure connection
```bash
govendor fetch -insecure github.com/ardanlabs/kit
```

- Fetching a package at a specific version
```bash
govendor fetch github.com/ardanlabs/kit@v1
```

- Fetching a package at a specific revision

```bash
govendor fetch github.com/ardanlabs/kit@a4bbce9fcae005b22ae5443f6af064d80a6f5a55
```

### `BETA` Syncing packages with respect to vendor.json 
 The `sync` provides a clean and clear means of synchronizing all packages added already in the vendor.json file, it 
pulls from each vendored package remote hosts.

- Sync a package with updates from upstream
```bash
govendor sync github.com/ardanlabs/kit
```

- Sync a package with upstreaming over insecure connection
```bash
govendor sync -insecure github.com/ardanlabs/kit
```

### Update all dependencies

```bash
govendor update +v
```

### List all dependencies

- List all dependencies both internal and external to the project even if not vendored

```bash
govendor list
```

- List all vendor files which are external to the project

```bash
govendor list +externa
```

- List all local and command line dependencies internal to package

```bash
govendor list +local,^prog 
```

- List all vendored, local command line package and all commandline external to package

```bash
    govendor list +vend,prog +local,program
```

- List all local dependencies without vendored status

```bash
 govendor list -no-status +local
```

### Remove all vendored packages

```bash
govendor remove +v
```

### Add a package to your govendor list

```bash
govendor add github.com/ardanlabs/kit
```
 
### Add a package to your list and its dependencies

```bash
govendor add github.com/ardanlabs/kit/...
```

### Update a single dependency

```bash
govendor update github.com/ardanlabs/kit
```
### Add/Update/Remove a package with its directory tree

```bash
govendor add -tree github.com/ardanlabs/kit
# same as
govendor add github.com/ardanlabs/kit/^
```
```bash
# The "tree" specifier already exists and doesn't need to be specified again.
govendor update github.com/ardanlabs/kit
```
```bash
# The "tree" specifier already exists and doesn't need to be specified again.
govendor remove github.com/ardanlabs/kit
```


### Add/Update/Remove package into vendored packages but use shortest version if conflict arises
** Conflict handling is slated to change in future releases **
```bash
govendor add -short github.com/ardanlabs/kit
```
```bash
govendor update -short github.com/ardanlabs/kit
```
```bash
govendor remove -short github.com/ardanlabs/kit
```

### Add/Update/Remove package into vendored packages but use longest version if conflict arises
** Conflict handling is slated to change in future releases **
```bash
govendor add -long github.com/ardanlabs/kit
```
```bash
govendor update -long github.com/ardanlabs/kit
```
```bash
govendor remove -long github.com/ardanlabs/kit
```

### Dry run package addition, update or removal process only printing actions that would be taken
```bash
govendor add -n github.com/ardanlabs/kit
```
```bash
govendor update -n github.com/ardanlabs/kit
```
```bash
govendor remove -n github.com/ardanlabs/kit
```

### Migrate package to use govendor instead of internal system

```bash
govendor migrate internal
```

### Migrate package to use govendor instead of godep

```bash
govendor migrate godep
```

### Migrate package to use govendor dependency with auto detect

```bash
govendor migrate auto
# same as
govendor migrate
```

###  Run go command in package and subpackage
Supported Commands: `[fmt, build, install, clean, test, vet, generate]`

```bash
govendor [command] +status +import-path-filter
```

*Example: Using the fmt command with govendor*

- Format all  packages,  subpackages and vendored packages with `fmt`

```bash
govendor fmt +all
```
- Fmt format only local non-vendored packages
```bash
govendor fmt +local
```
- Fmt format unused vendored
```bash
govendor fmt +unused
```


### Govendor Manifest File:  `./vendor/vendor.json`

Govendor uses a json document as its manifest file, found within your packages `./vendor` directory, appropriately named `vendor.json`, this file will contain all necessary information to keep track, update and sort the dependencies for your respective packages accordingly.

The file provides a optional means of setting ignore flags which allows `govendor` to ignore specific build tags, tests files, and architecture tags as necessary.

Example: To ignore all `test` and `appengine` build tags and corresponding files.

```json
{
    "ignore": "test appengine",
}
```