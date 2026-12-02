# EPM-Rest-API-Scripts

PowerShell and Python scripts for the Idira (CyberArk) Endpoint Privilege Manager REST APIs.

> **Note:** This project is provided as-is. It is not supported by Palo Alto Networks nor an official Idira solution.

## API documentation

[EPM developer documentation](https://docs.cyberark.com/epm/latest/en/content/landingpages/lpdeveloper.htm)

## Folders

- `PowerShell examples` has one script for each API.
  This includes scripts to create policies of many types (`Policies-09` and up), approve or reject temporary elevation, update a policy to remove deleted endpoints, search generated reports, get a report download URL, and delete videos.
- `Python examples` has the same scripts in Python.
- `Requested scripts` has scripts that people have asked for, in PowerShell and Python. `Delete-Duplicate-Endpoints` finds endpoints with the same name in a set, keeps the one seen most recently and deletes the rest. It lists what it would remove first and only deletes if you type DELETE. `Search-EPMEvents` searches the detailed events of a set by application (file name), user and/or computer name, in any combination with at least one of them, for a date range (default the last 30 days) and an optional event type such as `ElevationRequest`. It looks up the set by name, pages through every result and writes them to a CSV file.

## How to use

You need an Identity service user and its web app ID, and the tenant ID.

PowerShell:

1. Open a PowerShell window in the `PowerShell examples` folder.
2. Run a script, for example `.\00-Get-Token.ps1`.
3. Type in the values it asks for.

Python:

1. Open a terminal in the `Python examples` folder and run `pip install -r requirements.txt` once.
2. Run a script, for example `python 01-Get-Sets.py`.
3. Type in the values it asks for.

Every script signs in first, then asks for the EPM URL, the set ID and anything else the call needs. Nothing is saved. Every script prints what the API returns as indented JSON, with the same depth in PowerShell and Python.

The EPM URL has to be the EPM API address for your region, for example `https://api-na.epm.cyberark.cloud`. Every script checks it before calling the API, and stops with a short message if it is an Identity URL or not an EPM address. Scripts also stop with the HTTP status and the EPM error code and message when a call fails, and wait and retry when the service asks them to slow down.

Some scripts delete or change things. Read the name of the script before you run it.

## Support

This project is neither affiliated with nor endorsed, developed, or supported by Palo Alto Networks, Idira, or CyberArk. It is not an official Idira or CyberArk solution. Any official support channels offered by the vendor are not appropriate for seeking help with the implementation or function of this project.

Idira, CyberArk, Endpoint Privilege Manager (EPM), and Palo Alto Networks are trademarks of their respective owners.

This project is provided as-is, with no warranty. Use it at your own risk, and test in a non-production environment first.

Help should be sought by opening an issue in this repository.

## License

MIT. See [LICENSE](LICENSE).
