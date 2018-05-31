rstoetter\cSqlScript\cSqlScript - of API Reference pub
-------


* Class name: cSqlScript
* Namespace: rstoetter\cSqlScript

* Parent class: rstoetter\cSqlScript\rstoetter\cTextParser

The class cSqlScript executes mysql sql scripts. The namespace is rstoetter\cSqlScript.

It recognizes line delimiters and emulates found BEGIN, COMMIT and ROLLBACK statements
You can provide callables to be executed before and after each processed SQL statement




## properties of class cSqlScript
----------


*   public [cSqlScript::$m_a_callables](pub-rstoetter-cSqlScript-cSqlScript%3A%3A%24m_a_callables)
*   public [cSqlScript::$m_table_names](pub-rstoetter-cSqlScript-cSqlScript%3A%3A%24m_table_names)

## methods of class cSqlScript
-------

* [cSqlScript::ExecuteScript()](pub-rstoetter-cSqlScript-cSqlScript%3A%3AExecuteScript())
```
      public  boolean rstoetter\cSqlScript\cSqlScript::ExecuteScript()
```
* [cSqlScript::GetTableNameInNextLine()](pub-rstoetter-cSqlScript-cSqlScript%3A%3AGetTableNameInNextLine())
```
      public  string rstoetter\cSqlScript\cSqlScript::GetTableNameInNextLine()
```
* [cSqlScript::__construct()](pub-rstoetter-cSqlScript-cSqlScript%3A%3A__construct())
```
      public  mixed rstoetter\cSqlScript\cSqlScript::__construct(string $fname, array $a_callables, boolean $debug)
```
