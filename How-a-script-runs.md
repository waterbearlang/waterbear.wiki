Below are the main steps taken to run a script now. Some of the steps should be indented and some are choices (either wb-step or wb-expression) rather than sequential. I'm still figuring out how to represent all that better. Below the steps are some notes for improving the status quo.

1. Click "Run"
2. `startScript()`
3. `preload()`
4. `runScript()`
5. `runtime.startEventLoop()`
6. for each top-level block in workspace:
7. `block.run(globalScope)`
  8. `StepProto.run(scope)` -> `this.fn(scope, this.gatherValues(scope));`
  9. `ContextProto.run(scope)`-> `this.fn(scope, this.gatherValues(scope));`
  10. `ExpressionProto.run(scope)` -> `return this.fn(scope, this.gatherValues(scope));`
  11. `LocalProto.run` = `StepProto.run`
12. `block.gatherValues(scope)`
  12. `BlockProto.gatherValues(scope)` -> for each value (wb-value[type], wb-value[value], wb-row) in header `return getValue(scope)`
  14. `ExpressionProto.getValue(scope)` -> `return [this.getAttribute('value')` OR `BlockProto.gatherValues.call(this, scope)`
  15. `RowProto.getValue(scope)` -> [Can return a single item, an array, or null: should always return an array for simplicity] for item in `return this.children(wb-value:not(.hide), wb-local): return item.getValue()
  17. `LocalProto.getValue(scope)` -> `return this.find('wb-value`).getValue(scope);`
  18. `ValueProto.getValue(scope)` -> 
    19. if has child wb-expression as block: return block.run(scope) [This line gives me THE FEAR]
    20. else
    21. `primaryType = this.child(input, select).getAttribute('type').split(',')[0]`
    22. `value = this.child(input, select).value` OR `this.getAttribute('value')
    23. `return convert[primaryType](value) if convert[primaryType]` OR `return value`

When I go through the code and extract the essence like this there are clearly places where we can simplify and reduce repetition. Anywhere we can make all blocks have the same method seems like a win. Always returning something predictable from a method seems like a win. Not calling `.run()` in gatherValues seems like a win, but I have to figure out why that is there in the first place.

I want to iterate through all the blocks the same way, rather than going through each block in the top level and then letting those blocks iterate through their children. Not sure if that is possible since letting contexts manage their children is one of the benefits of contexts. Overall, any block that is running should be able to return what the next block to run should be so we can hook that process into a debugger to slow or pause the program running.

Currently we evaluate steps and contexts lazily, but expressions eagerly [is that always true?]. We'd like to evaluate everything lazily so that changing a value in an expression is reflected in the running code (reactivity).