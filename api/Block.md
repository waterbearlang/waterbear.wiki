> [Wiki](Home) ▸ [[API Reference]] ▸ **Block**

Initialize both menu (template) blocks and instance (script) blocks, maintain their state, serialize and deserialize them.

***

<a name="Block" href="Block#wiki-Block">#</a>
wb.__Block__(*obj*)

Registers a block and returns a HTML string for the block.

===

<a name="blockDesc" href="Block#wiki-blockDesc">#</a>
wb.__blockDesc__(*block*)

Returns the descriptor for the block.

* *block*: 

The descriptor has the following properties:

* id: ID of the block.
* scopeId: ID of the scope.
* scriptId: ID of the script.
* sockets: List of sockets?
```

===

<a name="blockRegistery" href="Block#wiki-blockRegistery">#</a>
wb.__blockRegistery__

===

<a name="changeName" href="Block#wiki-changeName">#</a>
wb.__changeName__(*event*)

Renames a block.

===

<a name="cloneBlock" href="Block#wiki-cloneBlock">#</a>
wb.__cloneBlock__(*block*)

===

<a name="codeFromBlock" href="Block#wiki-codeFromBlock">#</a>
wb.__codeFromBlock__(*block*)

===

<a name="registerSeqNum" href="Block#wiki-registerSeqNum">#</a>
wb.__registerSeqNum__(*seqNum*)

===

<a name="resetSeqNum" href="Block#wiki-resetSeqNum">#</a>
wb.__resetSeqNum__()

===

<a name="getSockets" href="Block#wiki-getSockets">#</a>
wb.__getSockets__()

===

<a name="getSocketValue" href="Block#wiki-getSocketValue">#</a>
wb.__getSocketValue__(*socket*)
