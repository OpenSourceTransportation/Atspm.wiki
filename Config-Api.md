# Config Api Information

## Purpose and usage

The **ConfigApi** is an Asp.net web api that is the external interface to the [Atspm/Data/ConfigContext.cs](https://github.com/OpenSourceTransportation/Atspm/blob/main/Atspm/Data/ConfigContext.cs). The **ConfigApi** is used to access all Location, Devices, Approaches, Detectors and other physical and virtual aspects of the Atspm configuration.

It implements the [OpenAPI 3+](https://swagger.io/specification/) and [OData 4+](https://www.odata.org/documentation/) standards.

## Example configuration settings

The **ConfigApi** supports Development, Staging and Production environments. 

Here are some example configurations for the different environments:

### Global configuration
[appsettings.json](https://github.com/user-attachments/files/17757787/appsettings.json)

### Development configuration
[appsettings.Development.json](https://github.com/user-attachments/files/17757786/appsettings.Development.json)

### Staging configuration
[appsettings.Staging.json](https://github.com/user-attachments/files/17757789/appsettings.Staging.json)

### Production configuration
[appsettings.Production.json](https://github.com/user-attachments/files/17757788/appsettings.Production.json)

