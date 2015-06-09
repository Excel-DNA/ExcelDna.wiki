Since version 0.33, Excel-DNA uses the `System.Diagnostics.Trace` mechanisms for diagnostic logging.
The `LogDisplay` mechanism from earlier versions are now integrated as a custom TraceListener.

Currently diagnostic logging is only enabled for two scenarios:
* Loading code and add-in details from the .dna file.
* Method registration.

## TraceSource

Excel-DNA defines the `ExcelDna.Integration` TraceSource.

## LogDisplay

## Configuration

### Default configuration

When no entries related to the `ExcelDna.Integration` TraceSource appear in the .config file, the following configuration is made for this TraceSource:

(Not sure yet...)

* ???? The `DefaultTraceListener` is removed from the list of Listeners for the `ExcelDna.In .
* ??? The `LogDisplayTraceListener` is added to the Listeners collection. Events at Warning level or higher will we written to the LogDisplay. Events at Error level will cause the LogDisplay window to appear (if it is not currently displayed). 

### Adding a trace file

### Removing the Default TraceListener

