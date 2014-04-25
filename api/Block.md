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

===

<a name="blockRegistery" href="Block#wiki-blockRegistery">#</a>
wb.__blockRegistery__

An object containing all the registered blocks.

===

<a name="changeName" href="Block#wiki-changeName">#</a>
wb.__changeName__(*event*)

Renames a block.

* *event*:

===

<a name="cloneBlock" href="Block#wiki-cloneBlock">#</a>
wb.__cloneBlock__(*block*)

Makes a copy of the block.

* *block*:

===

<a name="codeFromBlock" href="Block#wiki-codeFromBlock">#</a>
wb.__codeFromBlock__(*block*)

Returns the code for a specific block.

* *block*:

===

<a name="getSockets" href="Block#wiki-getSockets">#</a>
wb.__getSockets__()

Returns an array of all the sockets in a block.

===

<a name="getSocketValue" href="Block#wiki-getSocketValue">#</a>
wb.__getSocketValue__(*socket*)

Returns the value in a socket.

* *socket*:

===

<a name="registerSeqNum" href="Block#wiki-registerSeqNum">#</a>
wb.__registerSeqNum__(*seqNum*)

Sets sequence number to a specific value.

* *seqNum*: The new sequence number.

===

<a name="resetSeqNum" href="Block#wiki-resetSeqNum">#</a>
wb.__resetSeqNum__()

Resets sequence number to 0.