## Database Locking

### Pessimistic Locking

First reference - https://apps.dtic.mil/sti/pdfs/ADA103141.pdf

After Ted Codd’s pioneering paper appeared in CACM in June of
1970, there was an immediate debate between:
The relational advocates who argued that a simple data model
(tables) and a high level language (at the time Codd’s Data
Language Alpha or relational algebra; now SQL) were obviously
good, and should form the basis of a sensible DBMS architecture
The IMS and CODASYL advocates, who argued that it was
impossible to implement relational query languages efficiently.
Moreover, no real programmers could possibly understand Codd’s
query languages
It was obvious to many researchers that the next required steps
were to:

1) Specify more user-friendly relational query languages
2) Prove that relational DBMSs were practical

 System R (at
IBM Research) was the most fully developed.
Jim was one of the researchers working on System R

Two of the messy issues that had to be dealt with in any
implementation were:
crash recovery and
concurrency control. 


ACID was defined upon Jim Gray's formalization of the terms "transaction", "atomicity", "consistency", and "durability"
Properties were defined by Jim Gray in the 1970s

Gray defined them, acknowledging the pre-existing work on fault tolerance and high availability with replication and hot standbys

In 1983 Andreas Reuter and Theo Härder coined the acronym ACID

Jim Gray won the Turing Award 

Introduced record locking concept in -
Gray, Jim & Reuter, Andreas (1993), [Distributed Transaction Processing: Concepts and Techniques](https://archive.org/details/transactionproce0000gray/page/375)

#### Use Case 
Record locking is the technique of preventing simultaneous access to data in a database, to prevent inconsistent results.

The classic example is demonstrated by two [bank] clerks attempting to update the same bank account for two different transactions. Clerks 1 and 2 both retrieve (i.e., copy) the account's [record]. Clerk 1 applies and saves a transaction. Clerk 2 applies a different transaction to his saved copy, and saves the result, based on the original record and his changes, overwriting the transaction entered by clerk 1. The record no longer reflects the first transaction, as if it had never taken place.

A simple way to prevent this is to lock the file whenever a record is being modified by any user, so that no other user can save data. This prevents records from being overwritten incorrectly, but allows only one record to be processed at a time, locking out other users who need to edit records at the same time.

MySQL uses pessimistic locking

#### Features 

Read locks and write locks

#### Improvements
Multi granular locking 
Shared lock and exclusive lock

#### Constraints and Limitations
Lock maintenance overhead

Check for dead lock

Unnecessary speed loss when data is only read
The stateless nature of HTTP  makes locking infeasible for web user interfaces. It is common for a user to start editing a record, then leave without following a "cancel" or "logout" link. If locking is used, other users who attempt to edit the same record must wait until the first user's lock times out.

#### Outcome
Fault tolerance and Concurrency


### Optimistic Locking

#### Origin

Hsiang-Tsung Kung proposed optimistic concurrency control in 1981

#### Problem Statement

(1) Lock maintenance represents an overhead that is not present in the sequential
case. Even read-only transactions (queries), which cannot possibly affect the
integrity of the data, must, in general, use locking in order to guarantee that
the data being read are not modified by other transactions at the same time.
Also, if the locking protocol is not deadlock-free, deadlock detection must be
considered to be part of lock maintenance overhead.

(2) There are no general-purpose deadlock-free locking protocols for databases
that always provide high concurrency. Because of this, some research has
been directed at developing special-purpose locking protocols for various
special cases. For example, in the case of B-trees [l], at least nine locking
protocols have been proposed [2, 3,9, 10, 131.

(3) In the case that large parts of the database are on secondary memory,
concurrency is significantly lowered whenever it is necessary to leave some
congested node locked (a congested node is one that is often accessed, e.g.,
the root of a tree) while waiting for a secondary memory access.

(4) To allow a transaction to abort itself when mistakes occur, locks cannot be
released until the end of the transaction. This may again significantly lower
concurrency.

(5) Most important for the purposes of this paper, locking may be necessary only
in the worst case. Consider the following simple example: The directed graph
consists solely of roots, and each transaction involves one root only, any root
equally likely. Then if there are n roots and two processes executing transactions at the same rate, locking is really needed (if at all) every n transactions, on the average.


#### Define

The idea behind this optimistic approach is quite simple, and may be summarized as follows.
(1) Since reading a value or a pointer from a node can never cause a loss of
integrity, reads are completely unrestricted (however, returning a result from
a query is considered to be equivalent to a write, and so is subject to validation
as discussed below).
(2) Writes are severely restricted. It is required that any transaction consist of
two or three phases: a read phase, a validation phase, and a possible write
phase (see Figure 1). During the read phase, all writes take place on local
copies of the nodes to be modified. Then, if it can be established during the
validation phase that the changes the transaction made will not cause a loss
of integrity, the local copies are made global in the write phase. In the case
of a query, it must be determined that the result the query would return is
actually correct. The step in which it is determined that the transaction will
not cause a loss of integrity (or that it will return the correct result) is called
validation. 

Optimistic locking is a strategy where you read a record, take note of a version number (other methods to do this involve dates, timestamps or checksums/hashes) and check that the version hasn't changed before you write the record back. When you write the record back, you filter the update on the version to make sure it's atomic. (i.e. hasn't been updated between when you check the version and write the record to the disk) and update the version in one hit.

If the record is dirty (i.e. different version to yours) you abort the transaction and the user can re-start it.


#### Use Case 
This strategy is most applicable to high-volume systems and three-tier architectures, where you do not necessarily maintain a connection to the database for your session. In this situation, the client cannot actually maintain database locks as the connections are taken from a pool, and you may not be using the same connection from one access to the next.

Database locks serve to protect shared resources or objects. These protected resources could be:
Tables
Data Rows
Data blocks
Cached Items
Connections
Entire Systems
There are also many types of locks that can occur such shared locks, exclusive locks, transaction locks, DML locks, and backup-recovery locks. However, we will focus on one specific type of locking that I will call "transactional locking". 

Implement by checking previous value or by using version numbers

#### Features and Properties
Optimized Concurrency
Unrestricted reads
Faster than pessimistic locking 

#### Versions and Improvements

#### Constraints and Limitations
Not efficient when all nodes are root nodes
if contention for data resources is frequent, the cost of repeatedly restarting transactions hurts performance significantly

#### Outcome
Improved Concurrency
When conflicts are rare

### References
https://web.archive.org/web/20150930210334/http://www.sigmod.org/publications/sigmod-record/0806/p33.stonebraker.pdf
https://twobithistory.org/2017/12/29/codd-relational-model.html


