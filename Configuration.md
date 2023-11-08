# Configuration

The app needs configuration for source and destination adapters as well.  
The source adapter section contains configuration for API requests used to retrieve data from an external knowledge base.
Based on the type of the source adapter the number and the name of variables can differ.  
The destination adapter section contains configuration for sending data to your Genesys Cloud Organization.  
You can find documentation about how to create OAuth client to access Genesys Cloud API: https://help.mypurecloud.com/articles/create-an-oauth-client/

The configuration can be set either as Environment Variables or in a `.env` file.  
Documentation for using dotenv: https://github.com/motdotla/dotenv#%EF%B8%8F-usage

## Configure Zendesk as source
```
# The base url for Zendesk API (eg. https://<company>.zendesk.com)
ZENDESK_BASE_URL=
# Username and password for API authentication
ZENDESK_USERNAME=
ZENDESK_PASSWORD=
# The articles language to be synced
ZENDESK_LOCALE=
```

### Configure Salesforce as source
```
# The base url for Salesforce API (eg. https://<company>.my.salesforce.com)
SALESFORCE_BASE_URL=
# Used Salesforce API version (eg. v56.0)
SALESFORCE_API_VERSION=
# Username, password, clientId, cliendSecret for API authentication
SALESFORCE_USERNAME=
SALESFORCE_PASSWORD=
SALESFORCE_CLIENT_ID=
SALESFORCE_CLIENT_SECRET=
# Used language code (eg. en-us)
SALESFORCE_LANGUAGE_CODE=
# Names of article fields that contain parts of the content as comma separated values (eg. Question__c,Answer__c)
SALESFORCE_ARTICLE_CONTENT_FIELDS=
```

## Configure Genesys Cloud as source
```
GENESYS_SOURCE_LOGIN_URL=https://login.mypurecloud.com
GENESYS_SOURCE_BASE_URL=https://api.mypurecloud.com
GENESYS_SOURCE_CLIENT_ID=
GENESYS_SOURCE_CLIENT_SECRET=
GENESYS_SOURCE_KNOWLEDGE_BASE_ID=
```

## Configure destination
```
GENESYS_LOGIN_URL=https://login.mypurecloud.com
GENESYS_BASE_URL=https://api.mypurecloud.com
GENESYS_CLIENT_ID=
GENESYS_CLIENT_SECRET=
GENESYS_KNOWLEDGE_BASE_ID=
```

## Configure image handling
```
# Base url for relative image urls
RELATIVE_IMAGE_BASE_URL=
```
