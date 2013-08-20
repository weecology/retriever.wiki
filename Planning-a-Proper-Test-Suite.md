We need a proper test suite that isn't built on real data (though we also need some continuous testing real data sets; more on that later). It seems like there will be three categories of tests. The first will test the Retriever's ability to get data into Python in the expected form, the second the ability to manipulate data into standard forms within Python and the third will test pushing it into various DBMSs.

## Imports
* Are we detecting delimiters properly
* Handling special characters
* etc.

## Data munging
This will include tests of all our standard data munging:
* cross-tabs
* replacing column headers
* etc.

## Imports
Can we get the data from Python into the suite of DBMSs.

All of these tests will be built on small fixtures that represent the problem so that the tests execute quickly. For example, we can test the cross-tab code using fixtures like:

    site,area1,area2,area3
    A,1,1,1
    B,1,2,3
    C,2,2,2

with an expected output of:

    site,area
    A,1
    A,1
    A,1
    B,1
    B,2
    B,3
    C,2
    C,2
    C,2

## Plan of attack
The initial focus should be on ``lib`` and in particularly on ``lib.engine``.