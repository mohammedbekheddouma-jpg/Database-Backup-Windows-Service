# Database Backup Windows Service

A C# Windows Service designed to automate periodic full backups of a SQL Server database.

The service runs in the background, connects to SQL Server using ADO.NET, creates timestamped `.bak` backup files at configurable intervals, and records service activity and errors through a dedicated logging system.

## 🎯 Project Overview

Database backups are essential for protecting critical data and ensuring recovery in case of system failures, accidental data loss, or database-related issues.

This project automates the backup process through a Windows Service, eliminating the need for manual backup operations and providing a reliable background mechanism for scheduled database backups.

## 🚀 Core Features

- **Automated SQL Server Backups**
  - Performs full database backups automatically.
  - Generates `.bak` backup files.

- **Scheduled Execution**
  - Uses a timer to execute backups periodically.
  - Backup intervals can be configured dynamically.

- **Dynamic Configuration**
  - Database connection string.
  - Backup directory.
  - Log directory.
  - Backup interval.

- **Timestamped Backup Files**
  - Each backup receives a timestamp-based filename.
  - Helps organize and identify backups chronologically.

- **Logging & Monitoring**
  - Logs service start and stop events.
  - Records successful backup operations.
  - Stores backup file paths.
  - Records detailed errors.

- **Exception Handling**
  - Handles database connection failures.
  - Handles backup operation errors.
  - Logs exceptions for troubleshooting.

- **Console Mode**
  - Supports interactive execution for debugging.
  - Displays service activity directly in the console.
  - Allows testing before deployment as a Windows Service.

- **Windows Service Deployment**
  - Includes an Installer Class.
  - Supports installation and removal using `InstallUtil`.
  - Configured for automatic startup.

## 🛠️ Technologies

- C#
- .NET Framework
- Windows Services
- SQL Server
- ADO.NET
- Timers
- App.config
- Exception Handling
- Logging
- Visual Studio

## ⚙️ Configuration

The service uses `App.config` for dynamic configuration.

Example:

```xml
<appSettings>
    <add key="ConnectionString"
         value="Server=YOUR_SERVER;Database=YOUR_DATABASE;Integrated Security=True;" />

    <add key="BackupFolder"
         value="C:\DatabaseBackups" />

    <add key="LogFolder"
         value="C:\DatabaseBackups\Logs" />

    <add key="BackupIntervalMinutes"
         value="60" />
</appSettings>
