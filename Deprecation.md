The art of making a change with minimal impact to users.

# Minimizing impact on 3rd party repos

Besides the user and `nixpkgs`, 3rd party repos like `home-manager` and many others provide expressions. These generally need to be compatible with not just `master` but also the stable release(s).
If possible, a window during which both old and new solutions are available should be provided, to avoid warning fatigue and github issues about warnings.

Tools for automating this process: see `oldestSupportedRelease` and `isInOldestRelease` in `lib/trivial.nix`

Some more guidance would be helpful.
