# Behavior Endpoint configuration

This behavior extension is needed, because the WCF message handler closes the stream of the request body, before the request finishes. The extensions allows us to inject a custom message handler.

```XML
<behaviorExtensions>
        <add name="consoleOutputBehavior"
          type="TelemetryInitializers.ConsoleOutputBehaviorExtensionElement, TelemetryInitializers, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null"/>
</behaviorExtensions>
```

This applies the extension to the endpoint behavior.

```XML
<endpointBehaviors>
        <behavior name="devleapBehavior">
          <consoleOutputBehavior/>
        </behavior>
</endpointBehaviors>
```

# Instrumentation key

You need to set the instrumentation key in either the Azure Resource or Web.config of your project.

The line below should be added to you Web.config `<appSettings>` section.

```XML
<add key="InstrumentationKey" value="Insert your instrumentation key here"/>
```