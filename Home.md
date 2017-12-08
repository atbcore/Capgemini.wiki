# Informacje
[DB Info](https://github.com/atbcore/Capgemini/wiki/Db-info#db-info)

1. Utworzyć bazę danych o nazwie np. CapgeminiDb
2. Utworzyć uzytkownika np. Login=CapgeminiUser, Password=BigApple i nadać mu uprawnienia datareader i datawriter
3. Utworzyć tabelę oo nazwie Customer:

USE [CapgeminiDb]
GO

CREATE TABLE [dbo].[Customer](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Name] [varchar](50) NULL,
	[Surname] [varchar](50) NULL,
	[TelephoneNumber] [varchar](50) NULL,
	[Address] [varchar](250) NULL,
 CONSTRAINT [PK_Customer] PRIMARY KEY CLUSTERED (
	[Id] ASC
 )
)
GO

4. Ustawić odpowiedni connectstring w pliku hibernate.cfg.xml: <property name="connection.connection_string">...</property>

