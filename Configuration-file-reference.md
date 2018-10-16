The factor reset module requires changes made to the SharePoint web.config configuration file.

The SharePoint web.config file must have the `<lithnetOktaFactorManagement>` configuration section added to it in order to configure the module.

In the `<configSections>` element, the following line needs to be added
```xml
<section name="lithnetOktaFactorManagement" type="Lithnet.ResourceManagement.UI.OktaFactorManagement.AppConfigurationSection, Lithnet.ResourceManagement.UI.OktaFactorManagement"/>
```
Then the following section can then be added in the body of the web.config file. Note any of the parameters can be excluded, in which case, each setting will default to the value shown below.
```xml
<lithnetOktaFactorManagement    
                       oktaIDAttributeName="oktaObjectID" 
                       readFactorsAuthZAttributeName="oktaObjectID"
                       writeFactorsAuthZAttributeName="resetMfa">

</lithnetOktaFactorManagement>
```

There should be and existing `<appSettings>` section in the web.config. The following keys must be added to that section. If the section does not exist, create it.

```xml
<appSettings>
  <add key="okta-api-key" value="xxxxxxxxxxxxxxxxxx" />
  <add key="okta-tenant" value="https://lithnet.oktapreview.com/" />
<!-- Other existing app settings -->
</appSettings>
```

## Parameter definition
### okta-api-key
Required. An Okta API key for an account with access to view (and reset) user factors

### okta-tenant
Required. The URL of your Okta tenant. Ensure this does not include -admin on the tenant name.

### oktaIDAttributeName
Required. The name of the attribute that contains the user's Okta ID in the MIM service.

### readFactorsAuthZAttributeName
Optional. The name of the attribute in the MIM service that the user must have read permission on in order to view a user's factors. If left blank, all users can read user factors.

### writeFactorsAuthZAttributeName
Optional. The name of an attribute in the MIM service that the user must have write permission on in order to reset a user's factors. If left blank, factors cannot be reset.