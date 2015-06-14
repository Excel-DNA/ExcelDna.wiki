Since version 0.33, Excel-DNA uses the `System.Diagnostics.Trace` mechanisms for diagnostic logging.
The `LogDisplay` mechanism from earlier versions are now integrated as a custom TraceListener.

Currently diagnostic logging is only enabled for two scenarios:
* Loading code and add-in details from the .dna file.
* Method registration.

## TraceSource

Excel-DNA defines the `ExcelDna.Integration` TraceSource. By default, this TraceSource is configured with as SourceLevel.Warning, so will only source events that are at level Warning, Error or Critical.

To override the default SourceLevel, the configuration would look like this:
```xml
<system.diagnostics>
    <sources>
      <!-- Here we set the least severe SourceLevel that will be logged by the Excel-DNA TraceSource - 
           options are: 'Off', 'Critical', 'Error', 'Warning', 'Information', 'Verbose' and 'All' -
           the default (if no switchValue setting here) is 'Warning'. 
       -->
      <source name='ExcelDna.Integration' switchValue='Information'>
        <listeners>
          ...
        </listeners>
      </source>
    </sources>
</system.diagnostics>

```

## LogDisplayTraceListener

By default, a LogDisplayTraceListener is added to the Listeners of the ExcelDna.Integration TraceSource. This TraceListener is configured to write event messages to the Excel-DNA LogDisplay form, as follows:

```xml
<configuration>
  <system.diagnostics>
    <sources>
      <!-- By default the TraceSource is configured to source only Warning, Error and Fatal.
              the configuration can override this by setting switchValue, or create a SourceSwitch. 
              switchValue is a SourceLevel: Off, Critical, Error, Warning (default), Information, Verbose, All 
           LogDisplay is only shown if Errors are present.
      -->
      <source name="ExcelDna.Integration" switchValue="Verbose">
        <!--<source name="ExcelDna.Integration" switchName="sourceSwitch"
        switchType="System.Diagnostics.SourceSwitch">-->
        <listeners>
          <!--<remove name="Default" />-->
          <!--<clear/>-->
          <add name="LogDisplay" type="ExcelDna.Logging.LogDisplayTraceListener,ExcelDna.Integration">
            <!-- EventTypeFilter takes a SourceLevel: Off, Critical, Error, Warning (default), Information, Verbose, All -->
            <filter type="System.Diagnostics.EventTypeFilter" initializeData="All"/>
          </add>
          <add name="FileListener" type="System.Diagnostics.TextWriterTraceListener" initializeData="DnaAllTrace.log">
            <filter type="System.Diagnostics.EventTypeFilter" initializeData="All"/>
          </add>
        </listeners>
      </source>
    </sources>
    <!--<switches>
      <add name="sourceSwitch" value="Warning"/>
    </switches>  </system.diagnostics>-->
  </system.diagnostics>
</configuration>
```


## Configuration

### Default configuration

When no entries related to the `ExcelDna.Integration` TraceSource appear in the .config file, the following configuration is made for this TraceSource:

* The SourceLevel switch is set to `SourceLevel.Warning`
* The `LogDisplayTraceListener` is added to the Listeners collection. Events at Warning level or higher will we written to the LogDisplay. Events at Error level will cause the LogDisplay window to appear (if it is not currently displayed). 

### Disabling all default tracing (and still allow other TraceListeners to be configured)

* Remove the DefaultTraceListener: ...
* Set the Filter level for the LogDisplayTraceListener to Off: ...

### Adding a trace file

NB! Check relative paths with packed .config file.

### Tracing to NLog

The NLog logging framework can listen to System.Diagnostics.Trace events, and further route these to NLog targets.
* NLogTraceListener