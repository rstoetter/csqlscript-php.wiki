rstoetter\cSqlScript\cSqlScript - of API Reference dev
-------


* Class name: cSqlScript
* Namespace: rstoetter\cSqlScript

* Parent class: rstoetter\cSqlScript\rstoetter\cTextParser

The class cSqlScript executes mysql sql scripts. The namespace is rstoetter\cSqlScript.

It recognizes line delimiters and emulates found BEGIN, COMMIT and ROLLBACK statements
You can provide callables to be executed before and after each processed SQL statement




## properties of class cSqlScript
----------


*   public [cSqlScript::$m_a_callables](dev-rstoetter-cSqlScript-cSqlScript%3A%3A%24m_a_callables)
*   protected [cSqlScript::$m_actual_line_delimiter](dev-rstoetter-cSqlScript-cSqlScript%3A%3A%24m_actual_line_delimiter)
*   protected [cSqlScript::$m_found_delimiter](dev-rstoetter-cSqlScript-cSqlScript%3A%3A%24m_found_delimiter)
*   protected [cSqlScript::$m_mysqli](dev-rstoetter-cSqlScript-cSqlScript%3A%3A%24m_mysqli)
*   protected [cSqlScript::$m_next_line](dev-rstoetter-cSqlScript-cSqlScript%3A%3A%24m_next_line)
*   public [cSqlScript::$m_table_names](dev-rstoetter-cSqlScript-cSqlScript%3A%3A%24m_table_names)

## methods of class cSqlScript
-------

* [cSqlScript::ExecuteNextLine()](dev-rstoetter-cSqlScript-cSqlScript%3A%3AExecuteNextLine())
```
      protected  boolean rstoetter\cSqlScript\cSqlScript::ExecuteNextLine()
```
* [cSqlScript::ExecuteScript()](dev-rstoetter-cSqlScript-cSqlScript%3A%3AExecuteScript())
```
      public  boolean rstoetter\cSqlScript\cSqlScript::ExecuteScript()
```
* [cSqlScript::ExistsTable()](dev-rstoetter-cSqlScript-cSqlScript%3A%3AExistsTable())
```
      protected  static  boolean rstoetter\cSqlScript\cSqlScript::ExistsTable(\rstoetter\cSqlScript\mysqli $mysqli, string $tablename)
```
* [cSqlScript::GetNextLine()](dev-rstoetter-cSqlScript-cSqlScript%3A%3AGetNextLine())
```
      protected  boolean rstoetter\cSqlScript\cSqlScript::GetNextLine()
```
* [cSqlScript::GetTableNameInNextLine()](dev-rstoetter-cSqlScript-cSqlScript%3A%3AGetTableNameInNextLine())
```
      public  string rstoetter\cSqlScript\cSqlScript::GetTableNameInNextLine()
```
* [cSqlScript::__construct()](dev-rstoetter-cSqlScript-cSqlScript%3A%3A__construct())
```
      public  mixed rstoetter\cSqlScript\cSqlScript::__construct(string $fname, array $a_callables, boolean $debug)
```
