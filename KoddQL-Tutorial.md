# Table of Contents  
* [Selecting data](#selecting-data)  
  * [Projection](#projection)  
  * [Restriction](#restriction)  
  * [Join](#join)  
    * [Cross join](#cross-join)
    * [Natural join](#natural-join)
    * [Inner join](#inner-join) 
    * [Left inner join](#left-inner-join)  
    * [Right inner join](#right-inner-join) 
    * [Left outer join](#left-outer-join)  
    * [Right outer join](#right-outer-join)  
    * [Exclusive outer join](#exclusive-outer-join) 
    * [Full outer join](#full-outer-join)  
    * [Equijoin](#equijoin)
    * [Tips on join](#tips-on-join)
* [Updating data](#updating-data)
* [Removing data](#removing-data)
* [Editing table](#editing-table)
* [Editing database](#editing-database)
* [General](#general)
  * [Temporary variables](#temporary-variables)
  * [Temporary renaming](#temporary-renaming)

# Selecting data
All selection queries must end with **forwarding operator (->)** pointing to **RESULT** constant.

## Plain selection

To select all data from the table, you need to just specify table's name and forward it to **RESULT**.

|table| -> |RESULT|
|---|---|---|

## Projection
If you only need a part of table's columns, you can apply **projection**.<br/>

|table|[field1, field2]| -> |RESULT|
|---|---|---|---|

## Restriction
To select data by criteria, you need to use **restriction**.<br/>
Only those rows that match the condition will be returned.<br/>
> **Note:** You are not limited to only one expression, you can unite multiple by using logical operators between them. 

|table|[field1 θ field2]| -> |RESULT|
|---|---|---|---|

#### List of operations:
* Comparisions
  * (>, <, ==, <>, >=, <=)
* Arithmethic
  * (+, -, *, /, %)
* Logical
  * (&, |, ^)
* Grouping
  * ( "expr0" θ ("expr1" θ "expr2") )
* Similarity
  * Like ("string" ~ "wildcard")
  * In range ("number" ~ "lower limit" & "higher limit")
* Relational division
  * ( : )

## Join
To select data from multiple tables, you need to join them beforehand.
> **Note:** You can access tables' columns by using **L** and **R** constants.<br/>

### Cross join
|tableLeft| X |tableRight| -> |RESULT|
|---|---|---|---|---|

### Natural join
|tableLeft| [] |tableRight| -> |RESULT|
|---|---|---|---|---|

### Inner join
<img width="300" alt="portfolio_view" src="https://i.imgur.com/r0IK8Px.png"><br/>
|tableLeft|<[L.field θ R.field]>|tableRight| -> |RESULT|
|---|---|---|---|---|

### Left inner join
<img width="300" alt="portfolio_view" src="https://i.imgur.com/MsrSong.png"><br/>
|tableLeft|>[L.field θ R.field]|tableRight| -> |RESULT|
|---|---|---|---|---|

### Right inner join
<img width="300" alt="portfolio_view" src="https://i.imgur.com/H6A94O8.png"><br/>
|tableLeft|[L.field θ R.field]<|tableRight| -> |RESULT|
|---|---|---|---|---|

### Left outer join
<img width="300" alt="portfolio_view" src="https://i.imgur.com/kHiYp6a.png"><br/>
|tableLeft|[L.field θ R.field]>|tableRight| -> |RESULT|
|---|---|---|---|---|

### Right outer join
<img width="300" alt="portfolio_view" src="https://i.imgur.com/GnLiTnb.png"><br/>
|tableLeft|<[L.field θ R.field]|tableRight| -> |RESULT|
|---|---|---|---|---|

### Exclusive outer join
<img width="300" alt="portfolio_view" src="https://i.imgur.com/aegO8f3.png"><br/>
|tableLeft|>[L.field θ R.field]<|tableRight| -> |RESULT|
|---|---|---|---|---|

### Full outer join
<img width="300" alt="portfolio_view" src="https://i.imgur.com/hK99fXR.png"><br/>
|tableLeft|[L.field θ R.field]|tableRight| -> |RESULT|
|---|---|---|---|---|

### Equijoin
Equijoin differs from normal join by only using equality comparision as it's criteria.<br/>
As such, equijoins are specified by a list of column names, by which tables will be joined.
Every type of inner and outer joins have their respective equijoin versions.
|tableLeft|[field0, field1]|tableRight| -> |RESULT|
|---|---|---|---|---|

### Tips on join
To join more then two tables, you need to join them consequently:

|tableFirst|[L.field θ R.field]|tableSecond|[L.field θ R.field]|tableThird|...| -> |RESULT|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|

## Set operations

### Union

|tableLeft| UNION |tableRight| -> |RESULT|
|:-:|:-:|:-:|:-:|:-:|
|**tableLeft**| **\|** |**tableRight**| **->** |**RESULT**|

### Intersection

|tableLeft| INTERSECTION |tableRight| -> |RESULT|
|:-:|:-:|:-:|:-:|:-:|
|**tableLeft**| **&** |**tableRight**| **->** |**RESULT**|

### Difference

|tableLeft| COMPLEMENT |tableRight| -> |RESULT|
|:-:|:-:|:-:|:-:|:-:|
|**tableLeft**| **\\** |**tableRight**| **->** |**RESULT**|

### Symmetric difference

|tableLeft| DIFFERENCE |tableRight| -> |RESULT|
|:-:|:-:|:-:|:-:|:-:|
|**tableLeft**| **^** |**tableRight**| **->** |**RESULT**|

# Updating data

## By criteria

|[field1, field2] |{value1, value2} | -> |table|[θ]|
|---|---|---|---|---|

## All records

|[field1, field2] |{value1, value2} | -> |table|
|---|---|---|---|

# Creating data

## Single row

|table| AND |[field1, field2] |{value1, value2} | -> |table|
|---|---|---|---|---|---|

## Multiple rows

|table| AND |[field1, field2] |{|{value1, value2}|{value1, value2}|}|->|table|
|---|---|---|---|---|---|---|---|---|

# Removing data

## By criteria
|table|[θ]| -> |DELETE|
|---|---|---|---|

## All data
|table|[]| -> |DELETE|
|---|---|---|---|

> **Note:** Beware to not write **table -> DELETE**, as it removes the table itself. 

# Editing table

# Editing database

# General

## Temporary variables

## Temporary renaming