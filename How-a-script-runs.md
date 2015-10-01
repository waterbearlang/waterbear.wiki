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
12. `BlockProto.gatherValues(scope)` -> for each value (wb-value[type], wb-value[value], wb-row) in header
13. `return getValue(scope)`
14. `ExpressionProto.getValue(scope)` -> `return [this.getAttribute('value')` OR `BlockProto.gatherValues.call(this, scope)`
15. `RowProto.getValue(scope)` -> [Can return a single item, an array, or null: should always return an array for simplicity] for item in `return this.children(wb-value:not(.hide), wb-local):
16. return item.getValue()
17. `LocalProto.getValue(scope)` -> `return this.find('wb-value`).getValue(scope);`
18. `ValueProto.getValue(scope)` -> 
19. if has child wb-expression as block: return block.run(scope) [This line gives me THE FEAR]
20. else
21. `primaryType = this.child(input, select).getAttribute('type').split(',')[0]`
22. `value = this.child(input, select).value` OR `this.getAttribute('value')
23. `return convert[primaryType](value) if convert[primaryType]` OR `return value`