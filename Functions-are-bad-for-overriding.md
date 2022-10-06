When adding overriding to a function, both the input and the output typically need to be overridable. This creates some confusion:
 - Which overriding method should I use?
 - What happens when I invoke both? In what order should they be called?

Furthermore, implementing these methods in such a way that both can be called in any order is non-trivial leads to ad hoc non-composable code.

# Fixpoint alternative

Fixpoints of attribute sets, such as the module system and overlays only need one single overriding method. Function arguments can be represented by a nested attribute set in many cases, especially when the function is only invoked once.
