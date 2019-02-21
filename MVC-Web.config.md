# Instrumentation key

You need to set the instrumentation key in either the Azure Resource or Web.config of your project.

The line below should be added to you Web.config `<appSettings>` section.

```XML
<add key="InstrumentationKey" value="Insert your instrumentation key here"/>
```