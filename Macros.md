Rust macros are at token level. They can define new grammars.

I'm imagining macro-ish things at the tree level. They can transform from trees to trees but not define new grammars.

Not sure about providing convenient macro syntax yet or just compiler plugins, but I imagine many core constructs in Rio (if, loops, ...) are actually plugins/macros that transform trees.