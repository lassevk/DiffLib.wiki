Welcome to the DiffLib wiki!

This wiki will detail types and their methods, as well as examples of usage explaining how the types work.

Here's a list of the most useful types of the library:

* [`Diff`](Diff Class)
* [`DiffOperation`](Enum_DiffOperation)
* [`DiffElement<T>`](Struct_DiffElement_OfT)
* [`IDiffElementAligner<T>`](Interface_IDiffElementAligner_OfT)
    * [`BasicInsertDeleteDiffElementAligner<T>`](Class_BasicInsertDeleteDiffElementAligner_OfT)
    * [`BasicReplaceInsertDeleteDiffElementAligner<T>`](Class_BasicReplaceInsertDeleteDiffElementAligner_OfT)
    * [`StringSimilarityDiffElementAligner`](Class_StringSimilarityDiffElementAligner)
* [`Merge`](Class_Merge)
* [`IMergeConflictResolver<T>`](Interface_IMergeConflictResolver_OfT)
    * [`TakeLeftMergeConflictResolver<T>`](Class_TakeLeftMergeConflictResolver_OfT)
    * [`TakeRightMergeConflictResolver<T>`](Class_TakeRightMergeConflictResolver_OfT)
    * [`TakeLeftThenRightMergeConflictResolver<T>`](Class_TakeLeftThenRightMergeConflictResolver_OfT)
    * [`TakeLeftThenRightIfRightDiffersFromLeftMergeConflictResolver<T>`](Class_TakeLeftThenRightIfRightDiffersFromLeftMergeConflictResolver_OfT)
    * [`TakeRightThenLeftMergeConflictResolver<T>`](Class_TakeRightThenLeftMergeConflictResolver_OfT)
    * [`TakeRightThenLeftIfLeftDiffersFromRightMergeConflictResolver<T>`](Class_TakeRightThenLeftIfLeftDiffersFromRightMergeConflictResolver_OfT)
