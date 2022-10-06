When adding overriding to a function, both the input and the output typically need to be overridable. This creates some confusion:
 - Which overriding method should I use?
 - What happens when I invoke both? In what order should they be called?

Furthermore, implementing these methods in such a way that both can be called in any order is non-trivial leads to ad hoc non-composable code.

