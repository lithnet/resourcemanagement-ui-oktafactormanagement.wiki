# Installation

### 1. Download the SharePoint WSP package 
Download the latest package from the [releases](https://github.com/lithnet/resourcemanagement-ui-oktafactormanagement/releases) page

### 2. Install the module into the SharePoint farm

#### Using the SharePoint Management Shell
 ```powershell
 Add-SPSolution -LiteralPath "D:\temp\okta-factor-management.wsp"
 Install-SPSolution -Identity okta-factor-management.wsp -WebApplication "http://mimportal.my.domain" -Force -GACDeployment -FullTrustBinDeployment
 Enable-SPFeature -Identity okta-factor-management -Url "http://mimportal.my.domain/IdentityManagement"
 iisreset
 ```
#### Using stsadm
 ```
 stsadm -o addsolution -filename D:\temp\okta-factor-management.wsp
 stsadm -o deploysolution -name okta-factor-management.wsp -url http://fim/IdentityManangement/ -immediate -allowgacdeployment
 stsadm -o activatefeature -name okta-factor-management -url http://fim/IdentityManangement/
 ```

### 3. Edit your user view and edit RCDCs and include the following new control

 ```xml
<my:Control my:Name="ManageFactorsLink" my:TypeName="UocHyperLink" my:Caption="Manage factors" my:Description="" my:RightsLevel="{Binding Source=rights, Path=ObjectSID}">
   <my:Properties>
      <my:Property my:Name="Text" my:Value="View and reset factors for this user account"/>
      <my:Property my:Name="NavigateUrl" my:Value="~/_layouts/okta-factor-management/Factors.aspx?id=%Attribute_ObjectID%"/>
   </my:Properties>
</my:Control>
 ```

### 4. Perform an iisreset

When visiting the User Edit/View page, you should now have a link to the factor management page.

### 5. Register Event Source
Run the following command to register the event source
```powershell
New-EventLog -Source LithnetOktaFactorManagement -LogName Application
```
### 6. Assign appropriate permissions in MIM Service
The operator must be able to read the following attributes of the user they want to manage the factors for
- ObjectSID
- The attribute containing the user's Okta ID

### 7. Customize the module
You must modify the sharepoint web.config file to include your Okta tenant and API key information. See the [[Configuration file reference]] for more details.

# Upgrading
#### Using the SharePoint Management Shell
```
Update-SPSolution -Identity okta-factor-management.wsp -LiteralPath "D:\temp\okta-factor-management.wsp" -GACDeployment -FullTrustBinDeployment 
iisreset
```
#### Using stsadm
```
stsadm -o upgradesolution -name okta-factor-management.wsp -filename "d:\temp\okta-factor-management.wsp" -immediate -allowgacdeployment
```