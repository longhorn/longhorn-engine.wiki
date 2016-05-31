### Design target

Ultimately, We want to user able to:

1. Revert to any snapshot on the disk
2. Remove any snapshot on the disk

### Design

The revert to any snapshot implicates that we will have a tree alike presentation of snapshots of the volume.

The root of tree is presumed `backing file`, or a placeholder. The root won't change in any situation.

The remove command will result in snapshot marked as `removed`, and `removed` snapshot won't show in list of snapshot anymore. Then we need to decide what to do with `removed` snapshot node:

There are multiple conditions we need to deal with:

1. If it's the leaf node, and not in the live chain, it can be deleted immediately.
2. If it has only one child, and only one parent, the child of it will be coalesced into it, and replace it.
3. If it has more than one child, for each child we will need to duplicate the node, make each duplicated node has only one child and only one parent, then follow the case of 2.
4. If it's the leaf node within the live chain, it need to be coalesced into live image.

### Current plan
1. Implement the tree logic. `snapshot ls --tree` can show all snapshots, rest call will has parent information for each snapshot. After implemented, it should be easy to figure out the parent and children of each snapshot.
2. We will only support condition 1 and 2 described above. Other snapshots will be marked as `removed` but remain on the disk.
3. Delete snapshot operation will trigger GC process to scan whole tree, searching for removable nodes.

### Future plan
1. Improve the GC process to support condition 3. 
2. Support condition 4.