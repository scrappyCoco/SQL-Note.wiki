Зачастую возникает вопрос, в чем отличие CONTAINS от CONTAINSTABLE. В документации сказано, что CONTAINSTABLE предоставляет ранг, но по факту, ни разу не доводилось им воспользоваться.

```sql
-- Создание таблицы с данными
CREATE TABLE dbo.Company (
  CompanyId INT NOT NULL IDENTITY (1, 1),
  Inn       VARCHAR(12) CONSTRAINT CHK_dbo_Company_Inn CHECK (LEN(Inn) IN (10, 12)),
  Ogrn      VARCHAR(14) CONSTRAINT CHK_dbo_Company_Ogrn CHECK (LEN(Ogrn) IN (13, 15)),
  Okpo      VARCHAR(10) CONSTRAINT CHK_dbo_Company_Okpo CHECK (LEN(Okpo) IN (8, 10)),
  NameRu    VARCHAR(500)
  CONSTRAINT PK_dbo_Company PRIMARY KEY (CompanyId)
);

-- Создание FULLTEXT каталога.
CREATE FULLTEXT CATALOG ExampleFullTextCatalog WITH ACCENT_SENSITIVITY = ON;

-- Создание FULLTEXT индекса.
CREATE FULLTEXT INDEX ON dbo.Company (NameRu LANGUAGE RUSSIAN) KEY INDEX PK_dbo_Company ON ExampleFullTextCatalog;
```

Загрузка исходных данных [https://raw.githubusercontent.com/scrappyCoco/SQL-Note/master/Data/Company.csv](https://raw.githubusercontent.com/scrappyCoco/SQL-Note/master/Data/Company.csv).

```sql
SELECT *
FROM CONTAINSTABLE (dbo.Company, NameRu, 'Общество')

SELECT CompanyId
FROM dbo.Company
WHERE CONTAINS (NameRu, 'Общество')
```

План запроса:

![](https://github.com/scrappyCoco/SQL-Note/blob/master/Image/CONTAINS.PNG)

<h2>Вывод:</h2>
Если для поиска достаточно только идентификатора, то куда выгоднее выполнять CONTAINSTABLE, т.к. он не выполняет соединения с искомой таблицей, а только ищет в полнотекстовом каталоге.