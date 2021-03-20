# Table of Contents  
* [Selecting data](#selecting-data)  
  * [Projection](#projection)  
  * [Restriction](#restriction)  
  * [Join](#join)  
    * [Inner join](#inner-join) 
    * [Left inner join](#left-inner-join)  
    * [Right inner join](#right-inner-join) 
    * [Left outer join](#left-outer-join)  
    * [Right outer join](#right-outer-join)  
    * [Full outer join](#full-outer-join)  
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
> **Note**: You are not limited to only one expression, you can unite multiple by using logical operators between them. 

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
To select data from multiple tables, you need to join them first. There are 8 types of joins:

### Inner join
|tableLeft|<[L.field θ R.field]>|tableRight| -> |RESULT|
|---|---|---|---|---|

### Left inner join
|tableLeft|>[L.field θ R.field]|tableRight| -> |RESULT|
|---|---|---|---|---|

### Right inner join
|tableLeft|[L.field θ R.field]<|tableRight| -> |RESULT|
|---|---|---|---|---|

### Left outer join
|tableLeft|[L.field θ R.field]>|tableRight| -> |RESULT|
|---|---|---|---|---|

### Right outer join
|tableLeft|<[L.field θ R.field]|tableRight| -> |RESULT|
|---|---|---|---|---|

### Full outer join
|tableLeft|[L.field θ R.field]|tableRight| -> |RESULT|
|---|---|---|---|---|

### Exclusive outer join
|tableLeft|>[L.field θ R.field]<|tableRight| -> |RESULT|
|---|---|---|---|---|

You can access tables' columns by using **L** and **R** constants.<br/>

To join more then two tables, you need to join them consequently:

|tableFirst|[L.field θ R.field]|tableSecond|[L.field θ R.field]|tableThird|...| -> |RESULT|
|---|---|---|---|---|---|---|---|

# Updating data

# Removing data

# Editing table

# Editing database

# General

## Temporary variables

## Temporary renaming