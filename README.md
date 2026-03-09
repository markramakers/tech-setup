# Tech setup

Overview of default software for quickly setting up a new laptop/environment.

## Windows

### Azure
- Azure Storage Explorer
- Azure Data Studio

### PowerBI
- Tabular Editor
- PowerBI Desktop

### Git
- git bash

### Editors
- VSCode
- notepad++

### Virtualization
- Docker

## Microsoft Fabric

### Fabric CLI

Connect to your Fabric workspace using the [fabric-cli](https://github.com/microsoft/fabric-cli) Python package.

**Requirements:** Python 3.10+

**Install:**
```bash
pip install ms-fabric-cli
```

**Authenticate:**
```bash
# Interactive browser login
fab auth login

# Or use a service principal
fab auth login -u <client_id> -p <client_secret> --tenant <tenant_id>
```

**Connect to your workspace:**
```bash
fab ls                                  # List all workspaces
fab cd "My Workspace.workspace"         # Navigate into a workspace
fab ls -l                               # List workspace items with details
fab pwd                                 # Show current location
```

**Common operations:**
```bash
fab mkdir MyNotebook.notebook                          # Create a notebook
fab cp notebook1.notebook /Target.workspace/           # Copy between workspaces
fab export MyReport.report -o ./backup/                # Export an item
fab import NewNotebook.notebook -i ./definitions/nb.json  # Import an item
```
