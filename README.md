# Get Entra ID Device Group Membership Tool

## Overview
A lightweight, efficient PowerShell utility designed for Modern Workplace administrators and End-User Computing (EUC) engineers. This tool securely connects to the Microsoft Graph API to dynamically retrieve and cleanly format all Entra ID group memberships for a managed endpoint using only its standard human-readable computer name.

By targeting the specific backend database Object ID dynamically, this tool eliminates manual lookups in the Entra ID or Intune administration portals.

## Features
* **Dynamic Parameter Input:** Prompt-driven script execution supports native PowerShell parameters.
* **Granular Graph API Integration:** Uses strictly scoped Microsoft Graph API connections to enforce least-privilege security access guidelines.
* **Advanced Data Parsing:** Filters out raw JSON database payloads and converts complex arrays into clean, readable administrative tables.
* **Built-in Error Resilience:** Includes custom error handling to catch naming typos gracefully without exposing raw database errors.

## Prerequisites & Permissions
* **Required PowerShell Module:** `Microsoft.Graph` (Specifically the Authentication and Identity sub-modules).
* **Minimum API Scopes Required:** * `Device.Read.All`
  * `GroupMember.Read.All`

## Usage Example

```powershell
.\Get-DeviceGroupMembership.ps1 -ComputerName "COM-ABC1234"
