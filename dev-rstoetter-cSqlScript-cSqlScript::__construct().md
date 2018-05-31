Method __construct( )  - of API Reference dev
-----
```
 public   mixed rstoetter\cSqlScript\cSqlScript::__construct(string $fname, array $a_callables, boolean $debug)
```
* Namespace : rstoetter\cSqlScript
* Class name: [cSqlScript](dev-rstoetter-cSqlScript-cSqlScript)
* This method is defined by the class rstoetter\cSqlScript\cSqlScript

The constructor of cSqlScript objects

Example:



#### Arguments
* $fname **string** - &lt;p&gt;fname is the name of the script file to execute&lt;/p&gt;
* $a_callables **array** - &lt;p&gt;associative array with user defined functions to be called. Supported array keys are &#039;statement_before&#039;, &#039;statement_after&#039;, &#039;script_before&#039;, &#039;script_after&#039;. The value part should be a callable. The statement_xxx-callables receive the SQL processed statement as string as first parameter. The script_xxx-callables receive the script as string as first parameter&lt;/p&gt;
* $debug **boolean** - &lt;p&gt;whether debug messages should be displayed or not. It defaults to false&lt;/p&gt;





