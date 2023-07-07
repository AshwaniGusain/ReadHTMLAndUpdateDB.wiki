Database schema 


`create database Sectioninformation_db

USE Sectioninformation_db
GO

/****** Object: Table [dbo].[Sectioninformation_db] Script Date: 7/7/2023 3:26:00 PM ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE TABLE [dbo].[sectionInfo] (
    [Id]          INT          IDENTITY (1, 1) NOT NULL,
    [sys_heading] VARCHAR (50) NULL
);

CREATE TABLE [dbo].[sectioninfo_columns] (
    [Id]          INT            IDENTITY (1, 1) NOT NULL,
    [sys_id]      INT            NULL,
    [section_id]  INT            NULL,
    [column_name] VARCHAR (2000) NULL
);

CREATE TABLE [dbo].[sectioninfo_rowsdata] (
    [Id]             INT           IDENTITY (1, 1) NOT NULL,
    [system_id]      INT           NULL,
    [sectioninfo_id] INT           NULL,
    [column_id]      INT           NULL,
    [rowdata]        VARCHAR (MAX) NULL
);

CREATE TABLE [dbo].[systems] (
    [Id]       INT          IDENTITY (1, 1) NOT NULL,
    [sys_IP]   VARCHAR (50) NULL,
    [sys_name] VARCHAR (50) NULL
);`
