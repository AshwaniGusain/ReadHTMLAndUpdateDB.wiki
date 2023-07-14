

https://caiomsouza.medium.com/fix-for-powershell-script-not-digitally-signed-69f0ed518715
https://nuget.info/packages/HtmlAgilityPack/1.11.48
Database schema 

# Install the NuGet package provider if not already installed
if (-not (Get-PackageProvider -Name NuGet -ErrorAction SilentlyContinue)) {
    Install-PackageProvider -Name NuGet -Force
}

# Install the HtmlAgilityPack package
Install-Package -Name HtmlAgilityPack -ProviderName NuGet -Force


Exception calling "LoadFrom" with "1" argument(s): "Could not load file or assembly '
file:///C:\test\ReadHTMLAndUpdateDB-main\ReadHTMLAndUpdateDB-main\HtmlAgilityPack.dll
' or one of its dependencies. Operation is not supported. (Exception from HRESULT: 
0x80131515)"
At C:\test\ReadHTMLAndUpdateDB-main\ReadHTMLAndUpdateDB-main\FinalHTMLTODB.ps1:3 
char:1
+ [System.Reflection.Assembly]::LoadFrom("C:\test\ReadHTMLAndUpdateDB-m ..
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
