# High Level Design of `wso2sdk (cli)`
## 1. Installation
**`wso2sdk`** will be distributed through the `get.wso2sdk.io`. The main download command should be able to execute directly through the terminal as follows.
```
curl -s "https://get.wso2sdk.io" | bash
```
The distribution website will return a shell script which installs **`wso2sdk`** with dependancies and configures the environment.

> **TBD:** The **`wso2sdk`** installation might variable against installation type (environment specific such production and dev since the dev environment should only have the developer specific core features) and installation level (either global or user).

### 1.1. Directory Structure
Once the installation is completed following directory structure will be created.
> **TBD:** The root directory will be decided by the installation level which are global or user. 
```
~\.wso2sdk
   ├── bin                  # core runtime binaries
   ├── plugin               # plugins directory
   │   ├── ...
   │   └── plugin-x        
   ├── products             # wso2 product default download location
   │   └── wso2-product-x
   │       ├── default      # symbolic link to point the assigned default product
   │       ├── ...
   │       └── version-x
   └── .wso2sdkrc           # environment variables and etc  
```

## 2. Core functionalities
The **`wso2sdk`** should be capable to perform following core functionalities and rest of the features will be provided thorough plugins.

### 2.1. List available WSO2 products and dependencies
```
A. wso2sdk list
B. wso2sdk list [product]
```
> Note: It also needs to indicate installed products and the default product.

### 2.2. Install WSO2 products
```
A. wso2sdk install [product] [version]
B. wso2sdk install [product] [version] [location]
```
> TBD: It also needs to facilitate install WSO2 products into remote, docker, or kubernetes hosts and will be provided specific plugins.

### 2.2. Uninstall WSO2 products
```
wso2sdk uninstall [product] [version]
```

### 2.3. Link existing product
> TDB: Link an existing WSO2 product would be quite hard to implement, and decide after a proper POC 
```
wso2sdk link [location]
```

### 2.4. 