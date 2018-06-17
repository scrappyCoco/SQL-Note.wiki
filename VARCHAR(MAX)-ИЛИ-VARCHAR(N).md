# Введение
VARCHAR(MAX) способен сэкономить количество чтений при операциях KEY LOOKUP и CLUSTERED INDEX SCAN.
Также в данной статье говорится о том, что большие текстовые поля приносят много вреда при больших запросах.

# Описание
При проектировании таблиц РСУБД постоянно возникает вопрос, сколько выделить места под текстовые данные (10 символов для артикула товара, 150 для названия, max - для описания). Текстовые данные можно разделить на 2 типа:
1. Обычный текст в свободной форме (по которому строится FULLTEXT INDEX, это: название, описание и т.д);
2. Текстовый идентификатор (по которому строится B-TREE INDEX, это: артикул и т.д).

В примере данной статьи есть 3 текстовых идентификатора компании (ИНН, ОГРН, ОКПО), на каждом из которых имеется отдельный индекс. Не все они являются уникальными. Алгоритм идентификации компании включает в себя много стадий и разные комбинации ИНН, ОГРН, ОКПО (ИНН+ОГРН+ОКПО, ОКПО+ИНН, и т.д). Исходя из этого, на каждый этап алгоритма можно построить отдельный составной индекс, состоящий из всех необходимых столбцов, что бы избежать KEY LOOKUP. Но это чрезмерно расточительно. Придется идти по одному индексу и делать KEY LOOKUP в CLUSTERED INDEX, что бы получить недостающие текстовые идентификаторы.

```SQL
SELECT *
FROM dbo.Company
WHERE Inn = '1435126508'
      AND OGRN = '1021401070437'
      AND OKPO = '00439204'
```
![](https://github.com/scrappyCoco/SQL-Note/blob/master/Image/VarcharMax-2.PNG)

У каждой компании имеется название на русском и английском языке. Это совсем не правильно, ведь в большинстве запросов используется только один язык при выводе. В случае если извлекается только одна запись из таблицы - это еще не страшно. А вот когда происходит выгрузка 1М записей, то это создает дополнительную большую нагрузку на диск. Ведь считывается информация, которая не будет использована.
В таблице dbo.Company названия будут храниться прямо в строке кластеризованного индекса, а в dbo.CompanyMax - в LOB-DATA.

```SQL
-- Названия будут хранится в строке (IN-ROW-DATA).
CREATE TABLE dbo.Company (
  CompanyId INT NOT NULL IDENTITY (1, 1),
  Inn       VARCHAR(12) CONSTRAINT CHK_dbo_Company_Inn CHECK (LEN(Inn) IN (10, 12)),
  Ogrn      VARCHAR(14) CONSTRAINT CHK_dbo_Company_Ogrn CHECK (LEN(Ogrn) IN (13, 15)),
  Okpo      VARCHAR(10) CONSTRAINT CHK_dbo_Company_Okpo CHECK (LEN(Okpo) IN (8, 10)),
  NameRu    VARCHAR(500),
  NameEn    VARCHAR(500),
  CONSTRAINT PK_dbo_Company PRIMARY KEY (CompanyId),
  INDEX IX_Inn (Inn),
  INDEX IX_Ogrn (Ogrn),
  INDEX IX_Okpo (Okpo),
);

-- Названия будут хранится в другом месте (LOB-DATA).
CREATE TABLE dbo.CompanyMax (
  CompanyId INT NOT NULL IDENTITY (1, 1),
  Inn       VARCHAR(12) CONSTRAINT CHK_dbo_Company_Inn CHECK (LEN(Inn) IN (10, 12)),
  Ogrn      VARCHAR(14) CONSTRAINT CHK_dbo_Company_Ogrn CHECK (LEN(Ogrn) IN (13, 15)),
  Okpo      VARCHAR(10) CONSTRAINT CHK_dbo_Company_Okpo CHECK (LEN(Okpo) IN (8, 10)),
  NameRu    VARCHAR(MAX),
  NameEn    VARCHAR(MAX),
  CONSTRAINT PK_dbo_CompanyMax PRIMARY KEY (CompanyId),
  INDEX IX_Inn (Inn),
  INDEX IX_Ogrn (Ogrn),
  INDEX IX_Okpo (Okpo),
);

-- Данная инструкция будет помещать VARCHAR(MAX) в LOB-DATA. Если не написать этого, то DATABASE ENGINE будет пытаться записать в IN-ROW-DATA.
EXEC sys.SP_TABLEOPTION N'dbo.CompanyMax', N'large value types out of row', '1';

-- Данная таблица содержит общепринятые в РФ идентификаторы компаний. На основе их необходимо получить CompanyId из таблицы.
CREATE TABLE dbo.Import (
  ImportId  INT NOT NULL IDENTITY (1, 1),
  Inn       VARCHAR(12),
  Ogrn      VARCHAR(14),
  Okpo      VARCHAR(10),
  CompanyId INT,
  CONSTRAINT PK_dbo_Import PRIMARY KEY (ImportId)
);
```


Далее необходимо импортировать 15К компаний в таблицы dbo.Company, dbo.CompanyMax, dbo.Import (https://github.com/scrappyCoco/SQL-Note/blob/master/Data/Company.csv).

Первый этап идентификации компаний:
```SQL
SET STATISTICS IO ON;

UPDATE Import
SET CompanyId = Company.CompanyId
FROM (
       SELECT TOP (1000) *
       FROM dbo.Import
     ) AS Import
  INNER JOIN dbo.Company ON Import.Inn = Company.Inn
                            AND Import.Ogrn = Company.Ogrn
                            AND Import.Okpo = Company.Okpo;

UPDATE Import
SET CompanyId = CompanyMax.CompanyId
FROM (
       SELECT TOP (1000) *
       FROM dbo.Import
     ) AS Import
  INNER JOIN dbo.CompanyMax ON Import.Inn = CompanyMax.Inn
                               AND Import.Ogrn = CompanyMax.Ogrn
                               AND Import.Okpo = CompanyMax.Okpo;

SET STATISTICS IO OFF;
```

Результат:
> Table 'Import'. Scan count 1, logical reads 2009, physical reads 0, read-ahead reads 0, lob logical reads 0, lob physical reads 0, lob read-ahead reads 0.
> Table 'Worktable'. Scan count 0, logical reads 0, physical reads 0, read-ahead reads 0, lob logical reads 0, lob physical reads 0, lob read-ahead reads 0.
> Table 'Workfile'. Scan count 0, logical reads 0, physical reads 0, read-ahead reads 0, lob logical reads 0, lob physical reads 0, lob read-ahead reads 0.
> Table 'Company'. Scan count 1, logical reads **352**
, physical reads 0, read-ahead reads 0, lob logical reads 0, lob physical reads 0, lob read-ahead reads 0.

> Table 'Import'. Scan count 1, logical reads 2009, physical reads 0, read-ahead reads 0, lob logical reads 0, lob physical reads 0, lob read-ahead reads 0.
> Table 'Worktable'. Scan count 0, logical reads 0, physical reads 0, read-ahead reads 0, lob logical reads 0, lob physical reads 0, lob read-ahead reads 0.
> Table 'Workfile'. Scan count 0, logical reads 0, physical reads 0, read-ahead reads 0, lob logical reads 0, lob physical reads 0, lob read-ahead reads 0.
> Table 'CompanyMax'. Scan count 1, logical reads **163**, physical reads 0, read-ahead reads 0, lob logical reads 0, lob physical reads 0, lob read-ahead reads 0.

План запроса:
![План запроса](https://github.com/scrappyCoco/SQL-Note/blob/master/Image/VarcharMax-1.PNG)

Количество чтений уменьшилось почти в 2 раза.

# Вывод
Столбцы, которые имеют тип данных VARCHAR, которые могут быть очень большими желательно хранить в отдельных страницах (LOB DATA). Если они хранятся в IN-ROW DATA, это вызывает большое количество чтений текстовых данных (при операции KEY LOOKUP), которые по факту — не нужны.
Для включения режима сохранения в LOB необходимо написать:
```SQL
EXEC sys.SP_TABLEOPTION N'dbo.CompanyMax', N'large value types out of row', '1';
```