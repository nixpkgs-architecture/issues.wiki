Module system performance scales with the size of the application.

# Scalability and NixOS

A small application of the module system is fairly quick to evaluate; similarly, submodules are evaluated quickly.

NixOS evaluation is a bit slow because it has a huge number of modules and options. This isn't necessary but not entirely trivial to change; see [RFC 22 Minimal Module List](https://github.com/NixOS/rfcs/pull/22). Refactoring the NixOS domain logic itself has benefits beyond performance; mostly improved flexibility to use only parts or replace parts.

# Potential performance issues with the module system.

 - strictness induced by `attrsOf`
 - strictness induced by the need to check for `mkIf`s, causing the final value to be returned too soon
 - option trees are flattened, which might be inefficient, and might evaluate more option declarations than necessary in case of nesting
 - constant factor impact of type checking
 - constant factor impact of not-strictly-necessary but useful features like tracking option and definition locations (can we use more unsafeGetAttrPos?)

# See also

[Module System Replacements](./Module%20System%20Replacements)