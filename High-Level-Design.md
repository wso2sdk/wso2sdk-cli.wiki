# High Level Design of wso2sdk-cli
## 1. Installation
**`wso2sdk`** will be distributed through the `get.wso2sdk.io`. The main download command should be able to execute directly through the terminal as follows.
```
curl -s "https://get.wso2sdk.io" | bash
```
The distribution website will return a shell script which installs **`wso2sdk`** with dependancies and configures the environment.

> Note: The **`wso2sdk`** installation might variable against installation type (environment specific such production and dev since the dev environment should only have the developer specific core features) and installation level (either global or user).

### 1.1. Directory Structure
```
~\.wso2sdk
  |--| bin                # core runtime binaries
  |--| plugin             # plugins directory
  |--|--| plugin-1        
  |--| products           # wso2 product default download location
  |--|--| wso2-product-1
  |--|--|--| default      # symbolic to point the assigned default product
  |--|--|--| version-1
  |--| .wso2sdkrc         # environment variables and etc  
```

### 1.2. Installation steps