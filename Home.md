WIKI in English (translated using google translate)
ActiveRecord OpenEdge Adapter

JDBC OpenEdge to be included in the project

You must have JDBC [OpenEdge] (http://web.progress.com/en/openedge/index.html) (Commercial License). They are to be placed in the "lib" directory of your rails project. The following .jar files are required:

Base.jar
Openedge.jar
Util.jar
 Ids management

To manage ids, a DUMMY_SEQUENCE table defined with a single column and a DUMMY_SEQUENCE sequence must be created. The table must contain one and only one row.

The sequence must be specified as follows:

Increment: 1
Start: 0
Nomaxvalue
Cycle: yes
NOTE : This table and this sequence are automatically created by the adapter if they do not exist, by the following queries:

create table pub.DUMMY_SEQUENCE (id integer) insert into PUB.DUMMY_SEQUENCE(id) values(1) create sequence pub.dummy_sequence increment by 1, start with 0, nomaxvalue, cycle
create table pub.DUMMY_SEQUENCE (id integer) insert into PUB.DUMMY_SEQUENCE(id) values(1) create sequence pub.dummy_sequence increment by 1, start with 0, nomaxvalue, cycle 
 Management of dates

To assign a date to an AR attribute that corresponds to a date column in Progress OpenEdge, 
Is advised to use the Ruby Date class rather than strings ( 01-10-2007 ).

Example:

To insert the date value 20/09/2009

foo.date = Date.new(2009,9,20) foo.save # => 2009-09-20 dans la base foo.reload puts foo.date.strftime("%d/%m/%Y") # => 20/09/2009
foo.date = Date.new(2009,9,20) foo.save # => 2009-09-20 dans la base foo.reload puts foo.date.strftime("%d/%m/%Y") # => 20/09/2009 
To manage the date display format see Ruby On Rails Internationalization

foo.date = '2009-09-20' foo.save # => 2009-09-20 dans la base foo.reload puts foo.date.strftime("%d/%m/%Y") # => 20/09/2009
foo.date = '2009-09-20' foo.save # => 2009-09-20 dans la base foo.reload puts foo.date.strftime("%d/%m/%Y") # => 20/09/2009 
 Progress OpenEdge extent field management

Ruby side accesses and uses attributes that come from a Progress extent column in the most 
Natural environment.

Example in Progress: libel (extent: 5, subtype integer).

Use in Ruby: 



foo.libel[5] = 3 foo.save foo.libel[5] = nil foo.reload puts foo[5] # => 3 result = find ( :all, :conditions => [''libel[2] = ? '',4]) 

Warning : libel[0] contains nil , and does not correspond to a sub-column of libel on the Progress side.

 Database.yaml

Option adapter of database.yaml => openedge 
Example: 

 test adapter : openedge port : 20001 username : pca password : host : localhost database : appros 

 Find (: limit =>,: offset =>)

The notion of offset does not exist in Progress / SQL .

However, the adapter can still use the offset in the same way as with another base. An AR method has been overloaded for this, the resultset lines corresponding to the value of the offset are not instantiated into ruby ​​objects and not retuned.

 Migrations

 Progress OpenEdge Extent columns

When migrating from a Progress OpenEdge database to another database, the migration rake task manages the extent columns in the following way:

Progress: libel (extend: 5, subtype integer), will generate the columns: 
Libel__1 (type: INTEGER ) 
... 
Libel__5 (type: INTEGER )

 Columns CHAR x (n)

CHAR x (n) ==> VARCHAR

 Types CLOB and BLOB

In migrations scripts, do not set 'default value' for the types: text ( CLOB ) and: binary ( BLOB ). Progress OpenEdge databases do not accept default values ​​for these types.

Example: create_table ... t.text 'clob_field', default => '' ====> # Fail

 Creating indexes in migrations

In Progress OpenEdge databases, the first created index can not be deleted. In the migrations, you must therefore create the first index at the same time as the creation of the table in the same version of the migration file (create_table + add_index in self.up and drop_table in self.down). Will not be possible to delete the index: an error will occur during a migration to a previous version.

 Additional option for types: string in migrations

Progress OpenEdge columns have an additional "case sensitive" attribute. This additional attribute is managed by the adapter by the keyword: cs in the migrations options. The default value for this option is false.

Examples: 



def self.up create_table :posts do |t| t.string :name, :cs=> true t.integer :version end end def self.up add_column :posts, :adresse,:string, :default =>"adresse",:null=>false,:cs => true end 

 Casting Type

Progress OpenEdge	Progress / SQL	Rails
INTEGER	Integer	: Integer
TANK	Varchar	:string
INT64	Bigint	: Integer
DATED	dated	:dated
DECIMAL	Numeric (,)	:decimal
LOGICAL	Bit (1)	: Boolean
DATETIME	Timestamp	: Datetime
DATETIME -TZ	Timestamp with time zone	: Timestamp
BLOB	Lvarbinary (104857600)	: Binary
CLOB	Lvarchar (104857600)	: Text
RAW	Varbinary	: Binary
RECID ( depreciated )	Integer (10)	: Integer
ROWID	Bigint	: Integer
Note : No float type in Progress.

 Known Issues

The 'reload' of an AR object does not work if the model uses set_primary_keys pk1, pk2, .. (DR Nic gem composite_primary_keys) foo.attr = 1; foo.save ; foo.reload => Error foo.attr = 1; foo.save ; foo.reload => Error foo.attr = 1; foo.save ; foo.reload => Error . The reason for the bug was located in the composite_primary_keys gem.
If you are migrating from another database to a Progress OpenEdge database, be careful not to have column names that are Progress (level, status, ...) reserved words or contain special characters ('-', ...)
FactoryGirl does not quote column names in the conditions it passes to the Find (..,: conditions =>, ...), which causes a SQL error in the OpenEdge JDBC if, for example, one of the columns in the table is named ' Level '.