# ActiveRecord OpenEdge Adapter (translated via google translate and fixed somethings by hand)

##  JDBC OpenEdge connections jars to be included in project

You must have JDBC [OpenEdge] (http://web.progress.com/en/openedge/index.html) (Commercial License). They are to be placed in the "lib" directory of your rails project. The following .jar files are required:
* Base.jar
* Startedge.jar
* Util.jar


## Ids management

For ids management, a <code> DUMMY_SEQUENCE </code> table defined with a single column and a <code> DUMMY_SEQUENCE </code> must be created. The table must contain one and only one row.

The sequence must be specified as follows:
* increment: 1
* start: 0
* nomaxvalue
* cycle: oui
                                                                                                   
* NOTE *: This table and this sequence are automatically created by the adapter if they do not exist, by the following queries:

<pre>
<code>
  Create table pub.DUMMY_SEQUENCE (id integer)
  Insert into PUB.DUMMY_SEQUENCE (id) values (1)
  Create sequence pub.dummy_sequence increment by 1, start with 0, nameaxvalue, cycle
</code>
</pre>


## Management of dates

To assign a date to an AR attribute that corresponds to a date column in Progress OpenEdge,
Is recommended to use the Ruby Date class instead of strings (<code> 01-10-2007 </code>).

Example:

To insert the date value 20/09/2009

<pre>
<code>
  Foo.date = Date.new (2009,9,20)
  Foo.save # => 2009-09-20 in the database
  Foo.reload
  Puts foo.date.strftime ("% d /% m /% Y") # => 20/09/2009
</code>
</pre>

To manage the date display format see Ruby On Rails Internationalization

<pre>
<code>
  Foo.date = '2009-09-20'
  Foo.save # => 2009-09-20 in the database
  Foo.reload
  Puts foo.date.strftime ("% d /% m /% Y") # => 20/09/2009
</code>
</pre>

## Progress OpenEdge <code> extent </code> field management

Ruby side accesses and uses attributes that come from a Progress extent column in the most
Natural environment.

Example in Progress: libel (extent: 5, subtype integer).

Use in Ruby: 
<pre>
<code>
  foo.libel [5] = 3
  foo.save
  foo.libel [5] = nil
  foo.reload
  puts foo [5] # => 3
  result = find (: all,: conditions => ['' libel [2] =? '', 4])
</code>
</pre>

* Caution *: <code> libel [0] </code> contains <code> nil </code>, and does not match a Libel sub-column on the Progress side.

## Database.yaml

Option adapter of database.yaml => openedge
Example:
<pre> <code> 
  test
   adapter: openedge
   port: 20001
   username: pca
   password:
   host: localhost
   database: appros
</code>
</pre>

## Find (: limit =>,: offset =>)

The notion of offset does not exist in Progress / SQL.

However, the adapter can still use the offset in the same way as with another base. An AR method has been overloaded for this, the resultset lines corresponding to the value of the offset are not instantiated into ruby <200b><200b>objects and not retuned.

## Migrations

###  Progress OpenEdge Extent columns

When migrating from a Progress OpenEdge database to another database, the migration rake task manages the extent columns in the following way:

Progress: libel (extend: 5, subtype integer), will generate the columns:
Libel__1 (type: INTEGER)
... 
Libel__5 (Type: INTEGER)

### Columns CHAR x (n)

CHAR x (n) ==> VARCHAR (n / 2 + 1)

### Types CLOB and BLOB

In migrating scripts, do not set 'default value' for the types: text (CLOB) and: binary (BLOB). Progress OpenEdge databases do not accept default values <200b><200b>for these types.

Example: create_table ... t.text 'clob_field', default => '' ====> # Fail

### Creating indexes in migrations

In Progress OpenEdge databases, the first created index can not be deleted. In the migrations, you must therefore create the first index at the same time as the creation of the table in the same version of the migration file (create_table + add_index in self.up and drop_table in self.down). Will not be possible to delete the index: an error will occur during a migration to a previous version.

### Additional option for types: string in migrations

Progress OpenEdge columns have an additional "case sensitive" attribute. This additional attribute is managed by the adapter by the keyword: cs in the migrations options. The default value for this option is false.

Examples:
<pre>
<code>
  def self.up
    create_table: posts do | t |
       t.string: name,: cs => true
       t.integer: version 
    end
  end
  def self.up
     add_column: posts,: address,: string,: default => "address",: null => false,: cs => true
  end
</code> 
</pre> 

## Type Casting  

|Progress OpenEdge |Progress/SQL |Rails|
|:------------------|:-------------|:-----|                                                                  
| INTEGER | integer | :integer |
| CHAR | varchar | :string | 
| INT64 | bigint | :integer |
| DATE | date | :date |
| DECIMAL | numeric(,) | :decimal |
| LOGICAL | bit(1) | :boolean |
| DATETIME | timestamp | :datetime |
| DATETIME-TZ | Timestamp with time zone | :timestamp |
| BLOB | lvarbinary(104857600) | :binary |
| CLOB | lvarchar(104857600) | :text |
| RAW | varbinary | :binary |
| RECID (depreciated) | integer(10) | :integer |
| ROWID | bigint | :integer |

* Note *: No type <code> float </code> in Progress.

## Known Issues

* The 'reload' of an AR object does not work if the model uses set_primary_keys pk1, pk2, .. (DR Nic gem composite_primary_keys) <code> foo.attr = 1; Foo.save; Foo.reload => Error </code>. The reason for the bug was located in the composite_primary_keys gem.
* If you are migrating from another database to a Progress OpenEdge database, be careful not to have column names that are Progress (level, status, ...) reserved words or that contain special characters ('-', ' ...)
* FactoryGirl does not quote column names in the condition it passes to the Find (..,: conditions =>, ...), which results in a SQL error of the OpenEdge JDBC if for example one of the columns of the table Is called 'level'.                                             