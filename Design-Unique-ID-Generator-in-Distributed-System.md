## How unique ids are generated in a single system ?
* Primary key with autoincrement feature
* However it's not large enough to generate the unique ids for distributed system 

## Requirements

## Functional Requirement
* Length of the unique ids - 64 bit
* Should it contain alphanumeric or numerical values ? - Numerical
* On what basis we should increment the unique ids ? (by timestamp or by 1) - by timestamp
* Should it be sortable ? If yes then on what basis it should be sorted ? - timestamp
* Should be able to generate 100 million unique ids per day

## Non Functional Requirement
* High Availability
* Scalability

## Back of the envelope estimation
* 100 million unique ids per day
* 36500 million unique ids per year
* No. of years to deplete = 2^64/36500 million


## High Level Design

