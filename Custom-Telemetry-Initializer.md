# Code

You need to create a new C# class, which inherits the `ITelemetryInitializer` class from the `Microsoft.ApplicationInsights.Extensibility` namespace.

```C#
namespace MyNamespace
{
    public class MyInitializer: ITelemetryInitializer
    {

        public void Initialize(ITelemetry telemetry)
        {
            // Your code here!
        }
    }
} 
```

This class needs to be injected into the current Telemetry Configuration, which can be done either in code or in the ApplicationInsights.config.

## MVC - Code

To inject the initializer, you should add the code below to the `Application_start()` method in the Global.asax file.

```C#
TelemetryConfiguration.Active.TelemetryInitializers.Add(myInitializer);
```

## WCF - Code

To inject the initializer in WCF, you can either do it in your own structure, or in a static service constructor, as this will only be called once in the service lifetime.

```C#
TelemetryConfiguration.Active.TelemetryInitializers.Add(myInitializer);
```

## ApplicationInsights.config

To inject your initializer in the config file of ApplicationInsights, you must add the below code to the `TelemetryInitializers` section.

```XML
<Add Type="MyNamespace.MyInitializer, MyNamespace" />
```