# Data Api Information

## Purpose and usage

The **DataApi** is an Asp.net web api that is the external interface to the [Atspm/Data/EventLogContext.cs](https://github.com/OpenSourceTransportation/Atspm/blob/main/Atspm/Data/EventLogContext.cs). The **DataApi** is used to access all compressed device event logs by date and data type.

It implements the [OpenAPI 3+](https://swagger.io/specification/) standard.

## Example configuration settings

The **DataApi** supports Development, Staging and Production environments. 

Here are some example configurations for the different environments:

### Global configuration
[appsettings.json](https://github.com/user-attachments/files/17757906/appsettings.json)

### Development configuration
[appsettings.Development.json](https://github.com/user-attachments/files/17757905/appsettings.Development.json)

### Staging configuration
[appsettings.Staging.json](https://github.com/user-attachments/files/17757908/appsettings.Staging.json)

### Production configuration
[appsettings.Production.json](https://github.com/user-attachments/files/17757907/appsettings.Production.json)

