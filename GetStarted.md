# Get Started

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
```cs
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