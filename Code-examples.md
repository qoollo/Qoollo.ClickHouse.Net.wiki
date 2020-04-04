# Code examples

Now there are two example apps:
- `ConsoleExample` - the simple app to test [ClickHouseRepository](https://github.com/qoollo/Qoollo.ClickHouse.Net/wiki/ClickHouseRepository). 
- `WebApiExample` - simple .Net Core WebApi server, working with [ClickHouseAggregationgQueueProcessor](https://github.com/qoollo/Qoollo.ClickHouse.Net/wiki/ClickHouseAggregatingQueueProcessor). 

## ConsoleExample
`Reader` - example implementation of SELECT queries from ClickHouse using ClickHouseRepository. 

`Writer` - example implementation of BULK INSERT and CREATE TABLE queries using ClickHouseRepository.

`Entity` - example entity for writing and reading data.

## WebApiExample
Using this app you can test how `ClickHouseAggregationgQueueProcessor` works. 

To simplify queries to API - swagger was added. 

Also, async methods are used. 