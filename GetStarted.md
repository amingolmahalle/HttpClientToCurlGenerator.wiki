It’s easy to use **HttpClientToCurl**!  
You need to install the package in your **.NET** project and use the sample codes below to see how to call and work with the extensions.

---

## Installation

To add the package to your project from **NuGet**, use the following command:

```bash
dotnet add package HttpClientToCurl
```

Or visit the NuGet page here: <a href="https://www.nuget.org/packages/HttpClientToCurl" target="_blank">HttpClientToCurl</a>

---
## Quick Start

You can see quick samples of getting curl from **HttpClient** or **HttpRequestMessage** in .NET below:

### HttpClient Extension

You have **3 Quick ways** to see the generated curl script result from **HttpClient**:

#### Put it in a string variable

```csharp
string curlResult = httpClientInstance.GenerateCurlInString(httpRequestMessage);
```

#### Show it in the IDE console

```csharp
httpClientInstance.GenerateCurlInConsole(httpRequestMessage);
```
#### Write it into a file

```csharp
httpClientInstance.GenerateCurlInFile(httpRequestMessage);
```
*Additionally*, there is another overload option for adding everything as plain:
```
httpClientInstance.GenerateCurlInString(yourHttpMethod, "yourRequestUri", "yourHeader", "yourContent");
```
### HttpRequestMessage Extension

You have **3 Quick ways** to see the generated curl script result from **HttpRequestMessage**:

#### Put it in a string variable

```csharp
string curlResult = httpRequestMessageInstance.GenerateCurlInString(new Uri("http://localhost:1213/v1/"));
```

#### Show it in the IDE console

```csharp
httpRequestMessageInstance.GenerateCurlInConsole(new Uri("http://localhost:1213/v1/"));
```
#### Write it into a file

```csharp
httpRequestMessageInstance.GenerateCurlInFile(new Uri("http://localhost:1213/v1/"));
```
## Advanced Configuration (Optional)

The library works out of the box with no configuration required. When you need more control, each generation method accepts an optional configuration delegate that lets you customize the generated cURL.

#### Show it in the IDE console

Writes the generated cURL command to the console.

```csharp
httpClient.GenerateCurlInConsole(
    httpRequestMessage,
    cfg =>
    {
        cfg.TurnOn = true;
        cfg.NeedAddDefaultHeaders = true;
        cfg.EnableCodeBeautification = false;
        cfg.RedactedHeaders = sensitiveHeaders;
    });
```

| Configuration | Description | Default |
|---------------|-------------|---------|
| `TurnOn` | Enables or disables cURL generation. | `true` |
| `NeedAddDefaultHeaders` | Includes default `HttpClient` headers in the generated cURL. | `true` |
| `EnableCodeBeautification` | Applies syntax highlighting/coloring in the console. | `false` |
| `RedactedHeaders` | Redacts the values of specified headers in the generated cURL. | `null` |

> **Note**
> Some IDE consoles automatically wrap long lines. If that happens, copy the output and remove the inserted line breaks before using the cURL command.

---

#### Write it into a file

Writes the generated cURL command to a `.curl` file.

```csharp
httpClient.GenerateCurlInFile(
    httpRequestMessage,
    cfg =>
    {
        cfg.TurnOn = true;
        cfg.NeedAddDefaultHeaders = true;
        cfg.Filename = "request.curl";
        cfg.Path = @"C:\Temp";
        cfg.RedactedHeaders = sensitiveHeaders;
    });
```

| Configuration | Description | Default |
|---------------|-------------|---------|
| `TurnOn` | Enables or disables file generation. | `true` |
| `NeedAddDefaultHeaders` | Includes default `HttpClient` headers in the generated cURL. | `true` |
| `Filename` | Specifies the output filename. | Current date (for example, `20220910.curl`) |
| `Path` | Specifies the directory where the file is saved. | `ProjectDirectory/bin/Debug/netX` |
| `RedactedHeaders` | Redacts the values of specified headers in the generated cURL. | `null` |

---

#### Put it in a string variable

Returns the generated cURL command as a string.

```csharp
string curlResult = httpClient.GenerateCurlInString(
    httpRequestMessage,
    cfg =>
    {
        cfg.RedactedHeaders = sensitiveHeaders;
    });
```

| Configuration | Description | Default |
|---------------|-------------|---------|
| `RedactedHeaders` | Redacts the values of specified headers in the generated cURL. | `null` |

---

* You can see **more samples** in the Functional Tests Directory. [More Samples](https://github.com/amingolmahalle/HttpClientToCurlGenerator/blob/master/tests/HttpClientToCurlTest/FunctionalTest)