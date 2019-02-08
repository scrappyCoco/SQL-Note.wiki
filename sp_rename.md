При переименовании названия функции, процедуры или представления используется процедура sp_rename. Каково было открытие, когда узнал, что она не заменяет заголовок в sys.sql_modules, и sys.syscomments. Судя по всему при модификации текста процедуры/функции/представления в SSMS написаны костыли по замене заголока объекта на актуальный. К примеру, создадим фукнцию, переименуем ее, и помотрим, как она будет выглядить.
```sql
CREATE FUNCTION dbo.MyFunc()
  RETURNS INT
AS
BEGIN
  RETURN 1;
END
```
Переименовываем только что созданную функцию в Object Explorer на "dbo.MyUpdatedFunc". В Object Explorer появляется новое название на месте прежднего. Теперь открываем её и видим в редакторе новое название. Но настоящее значение можно увидеть запросом:
```sql
SELECT
  sql_modules.*
FROM sys.objects
INNER JOIN sys.sql_modules ON sql_modules.object_id = objects.object_id
WHERE objects.name = 'MyUpdatedFunc';
```
Результат:

![sp_rename](https://github.com/scrappyCoco/SQL-Note/blob/master/Image/SpRename.PNG)

Как видно, название в теле функции осталось преждним. Исходя из этого, можно сделать вывод, что в MSSQL при модификации процедур используются всеми "любимые" костыли.

На самом деле этот [факт](https://docs.microsoft.com/ru-ru/sql/relational-databases/system-stored-procedures/sp-rename-transact-sql?view=sql-server-2017) задокументирован:
> Renaming a stored procedure, function, view, or trigger will not change the name of the corresponding object either in the definition column of the sys.sql_modules catalog view or obtained using the OBJECT_DEFINITION built-in function. Therefore, we recommend that sp_rename not be used to rename these object types. Instead, drop and re-create the object with its new name.

И на десерт - товарищи из всеми известной компании, в качестве решения, предлагают каждый раз удалять и создавать заново процедуру, когда возникает необходимость в перименовывании.