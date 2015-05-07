# Check Reorg (check_reorg.sh)

If you are using the REORGCHK, this check_reorg.sh software does all of the same work. Plus this script determines what reorg should be done by ensuring that the threshold formulas are relevant to your workload.  Using the following rules of thumb to interpret the formula at the database engine level, and you should be able to limit the frequency and impact of reorgs dramatically.
 F1: Determines how often overflow records are accessed using the overflow accesses monitor element.
 F2, F3: Checks the formulas are related to the free space to be gained by reorganizing the table.
 F4: Checks for clustering index this is related to the clustering ratio of an index. 
 F5, F6: Checks for the CLEANUP option this is related to whether you should rebuild the indexes. 
 F7: Checks if pseudo-deleted keys don’t have an impact, this related to the number of pseudo-deleted RIDs on non-pseudo-empty pages. 
 F8: Checks if pseudo-empty leaf pages don’t have an impact this is related to the number of pseudo-empty leaf pages. 

### In sum, this software reduces the need to perform reorgs
The software checks if the reorg is even necessary and if there are alternative ways of achieving the desired outcome of the reorg.

The software does not perform a reorg without first understanding what is to be gained by it. 

* Reducing the size and number of levels in the index
* Reducing the number of pseudo-deleted keys in the index
* Increasing the sequentially of the index pages, thereby improving the I/O performance of index range scans

DB2 index management algorithms work towards eliminating the need for explicit reorgs in many cases. 
Similarly, check_reorg.sh checks the reasons why it might perform table reorgs, including:

* Re-clustering data rows with respect to index keys, thereby improving the I/O performance of some access plans.
* Reclaiming embedded free space
* Eliminating overflow records
* Compressing a table

The software uses a number of strategies to achieve these outcomes; and only does the work needed.
