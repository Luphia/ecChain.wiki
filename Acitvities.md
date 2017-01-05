# ecChain
Simple block chain library

## Events

### Startup events
* broadcast ask current block
* download current block

### Passive events
* add record
* broadcast record
* broadcast package block

### Active events
* broadcast record
* broadcast package block

## Process

### Download block
* remove exists block with same order
* find previous block
* download previous block if not exists
