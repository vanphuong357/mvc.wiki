<?xml version="1.0" encoding="utf-8"?>
<!--
  For more information on how to configure your ASP.NET application, please visit
  http://go.microsoft.com/fwlink/?LinkId=169433
  -->
<configuration>
  <configSections>
    <!-- For more information on Entity Framework configuration, visit http://go.microsoft.com/fwlink/?LinkID=237468 -->
    <section name="entityFramework" type="System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=4.4.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />
    <sectionGroup name="applicationSettings" type="System.Configuration.ApplicationSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089">
      <section name="Chemical.Properties.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />
    </sectionGroup>
  </configSections>
  <connectionStrings>
    <add name="ChemicalEntities" connectionString="metadata=res://*/Models.ChemicalModel.csdl|res://*/Models.ChemicalModel.ssdl|res://*/Models.ChemicalModel.msl;provider=System.Data.SqlClient;provider connection string=&quot;data source=192.168.35.43;initial catalog=Chemical;persist security info=True;user id=sa;password=1;MultipleActiveResultSets=True;App=EntityFramework&quot;" providerName="System.Data.EntityClient" />
  </connectionStrings>
  <appSettings>
    <add key="webpages:Version" value="2.0.0.0" />
    <add key="webpages:Enabled" value="false" />
    <add key="PreserveLoginUrl" value="true" />
    <add key="ClientValidationEnabled" value="true" />
    <add key="UnobtrusiveJavaScriptEnabled" value="true" />
  </appSettings>
  <system.web>
    <compilation debug="true" targetFramework="4.0">
      <assemblies>
        <add assembly="System.Data.Entity, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" />
      </assemblies>
    </compilation>
    <pages>
      <namespaces>
        <add namespace="System.Web.Helpers" />
        <add namespace="System.Web.Mvc" />
        <add namespace="System.Web.Mvc.Ajax" />
        <add namespace="System.Web.Mvc.Html" />
        <add namespace="System.Web.Optimization" />
        <add namespace="System.Web.Routing" />
        <add namespace="System.Web.WebPages" />
      </namespaces>
    </pages>
    <authorization>
      <allow users="?" />
    </authorization>
  </system.web>
  <system.webServer>
    <validation validateIntegratedModeConfiguration="false" />
    <modules runAllManagedModulesForAllRequests="true" />
    <handlers>
      <remove name="ExtensionlessUrlHandler-ISAPI-4.0_32bit" />
      <remove name="ExtensionlessUrlHandler-ISAPI-4.0_64bit" />
      <remove name="ExtensionlessUrlHandler-Integrated-4.0" />
      <add name="ExtensionlessUrlHandler-ISAPI-4.0_32bit" path="*." verb="GET,HEAD,POST,DEBUG,PUT,DELETE,PATCH,OPTIONS" modules="IsapiModule" scriptProcessor="%windir%\Microsoft.NET\Framework\v4.0.30319\aspnet_isapi.dll" preCondition="classicMode,runtimeVersionv4.0,bitness32" responseBufferLimit="0" />
      <add name="ExtensionlessUrlHandler-ISAPI-4.0_64bit" path="*." verb="GET,HEAD,POST,DEBUG,PUT,DELETE,PATCH,OPTIONS" modules="IsapiModule" scriptProcessor="%windir%\Microsoft.NET\Framework64\v4.0.30319\aspnet_isapi.dll" preCondition="classicMode,runtimeVersionv4.0,bitness64" responseBufferLimit="0" />
      <add name="ExtensionlessUrlHandler-Integrated-4.0" path="*." verb="GET,HEAD,POST,DEBUG,PUT,DELETE,PATCH,OPTIONS" type="System.Web.Handlers.TransferRequestHandler" preCondition="integratedMode,runtimeVersionv4.0" />
    </handlers>
  </system.webServer>
  <runtime>
    <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
      <dependentAssembly>
        <assemblyIdentity name="Newtonsoft.Json" publicKeyToken="30ad4fe6b2a6aeed" culture="neutral" />
        <bindingRedirect oldVersion="0.0.0.0-6.0.0.0" newVersion="6.0.0.0" />
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="DotNetOpenAuth.Core" publicKeyToken="2780ccd10d57b246" />
        <bindingRedirect oldVersion="0.0.0.0-4.1.0.0" newVersion="4.1.0.0" />
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="DotNetOpenAuth.AspNet" publicKeyToken="2780ccd10d57b246" />
        <bindingRedirect oldVersion="0.0.0.0-4.1.0.0" newVersion="4.1.0.0" />
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="System.Web.Helpers" publicKeyToken="31bf3856ad364e35" />
        <bindingRedirect oldVersion="1.0.0.0-2.0.0.0" newVersion="2.0.0.0" />
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="System.Web.Mvc" publicKeyToken="31bf3856ad364e35" />
        <bindingRedirect oldVersion="0.0.0.0-4.0.0.0" newVersion="4.0.0.0" />
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="System.Web.WebPages" publicKeyToken="31bf3856ad364e35" />
        <bindingRedirect oldVersion="1.0.0.0-2.0.0.0" newVersion="2.0.0.0" />
      </dependentAssembly>
      <dependentAssembly>
        <assemblyIdentity name="WebGrease" publicKeyToken="31bf3856ad364e35" />
        <bindingRedirect oldVersion="0.0.0.0-1.3.0.0" newVersion="1.3.0.0" />
      </dependentAssembly>
    </assemblyBinding>
  </runtime>
  <entityFramework>
    <defaultConnectionFactory type="System.Data.Entity.Infrastructure.LocalDbConnectionFactory, EntityFramework">
      <parameters>
        <parameter value="v11.0" />
      </parameters>
    </defaultConnectionFactory>
  </entityFramework>
  <applicationSettings>
    <Chemical.Properties.Settings>
      <setting name="PageSize" serializeAs="String">
        <value>10</value>
      </setting>
      <setting name="TempFolder" serializeAs="String">
        <value>Omega.Chemicals</value>
      </setting>
      <setting name="MailServer" serializeAs="String">
        <value>mail.omegachem.com.au</value>
      </setting>
      <setting name="MailUser" serializeAs="String">
        <value>coa</value>
      </setting>
      <setting name="MailPassword" serializeAs="String">
        <value>Welcome1</value>
      </setting>
      <setting name="MailUrl" serializeAs="String">
        <value>https://mail.omegachem.com.au/EWS/Exchange.asmx</value>
      </setting>
      <setting name="CertificateFileName" serializeAs="String">
        <value>Certificate.pdf</value>
      </setting>
      <setting name="DateFormatJs" serializeAs="String">
        <value>dd/mm/yyyy</value>
      </setting>
      <setting name="DateFormatCSharp" serializeAs="String">
        <value>dd/MM/yyyy</value>
      </setting>
      <setting name="Website" serializeAs="String">
        <value>http://www.omegachem.com.au/</value>
      </setting>
      <setting name="WebsiteName" serializeAs="String">
        <value>omegachem.com.au</value>
      </setting>
      <setting name="EmailLink" serializeAs="String">
        <value>mailto:info@omegachem.com.au</value>
      </setting>
      <setting name="EmailAddress" serializeAs="String">
        <value>info@omegachem.com.au</value>
      </setting>
      <setting name="ImageBase64" serializeAs="String">
        <value>&lt;img alt="" src="data:image/gif;base64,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" /&gt;</value>
      </setting>
      <setting name="TestTextFormat" serializeAs="String">
        <value>ID: {0} - BN: {1}</value>
      </setting>
    </Chemical.Properties.Settings>
  </applicationSettings>
</configuration>