Conda-smithy 3.0.0.rc1 switches to conda-build=3. In conda-smithy 3.0.0, we use
a central configuration file from `conda-forge-pinning` for the build matrices
and versions of specific packages.

When a rerendering happens, conda-smithy will render the recipe using conda-build
and output configuration files for each job and save them in `.ci_support` file.
For example there's a output configuration file for each OS, each python version, 
etc.

These output configuration files are stripped to variables that are used in the build
and therefore a change in the config files in `.ci_support` folder implies that
there needs to be a new build.

Pinning of packages are handled by the same configuration file and conda-build.
This means that packages need not be pinned manually. For eg:
```
requirements:
  build:
    - gmp 6.1.*
  run:
    - gmp 6.1.*
```
can be replaced by

```
requirements:
  build:
    - gmp
```
Note that `gmp` need not be in run requirements as `run_exports` feature of
conda-build will add it automatically.

When there's a new ABI version of `gmp` (say 7.0), then the conda-forge-pinning
will be updated. A rerendering of a package using `gmp` will change. Therefore
to check that a recipe needs to be rebuilt for updated pinnings, you only need
to check if the package needs a rerender.

conda-build-all's build matrices is removed in conda-smithy=3. To get a build
matrix, create a `conda_build_config.yaml` file inside `recipe` folder, which
will give you 2 builds and you can use the selector `VTK_WITH_OSMESA

```yaml
VTK_WITH_OSMESA:
  - False
  - True
```

#652

- conda-forge-build-setup is replaced by conda-forge-ci-setup - #681, #677
- change LICENSE to LICENSE.txt in feedstocks - #684
- Use Travis-CI API 3 - #679
- Linter error if recipes are added to `recipes/example` - #686
- Linter error if recipe exists in bioconda - #649


