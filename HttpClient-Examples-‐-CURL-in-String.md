💡 The examples below use POST requests via the **HttpClient extension**, but the package also supports GET, PUT, DELETE, and PATCH, and works with JSON, XML, or other content types.

## Using HttpRequestMessage

```csharp
using System;
using System.Net.Http;
using System.Text;
using HttpClientToCurl;

class Program
{
    static void Main()
    {
         string requestBody = /*lang=json,strict*/ @"{""name"":""sara"",""requestId"":10001001,""amount"":20000}";

         var requestUri = "api/test";
         var httpRequestMessage = new HttpRequestMessage(HttpMethod.Post, requestUri) { Content = new StringContent(requestBody, Encoding.UTF8,                         MediaTypeNames.Application.Json) };
        httpRequestMessage.Headers.Add("Authorization", "Bearer 4797c126-3f8a-454a-aff1-96c0220dae61");

        using var httpClient = new HttpClient();
        httpClient.BaseAddress = new Uri("http://localhost:1213/v1/");

        string curl= httpClient.GenerateCurlInString(httpRequestMessage);
        Console.WriteLine("Generated curl command:\n");
        Console.WriteLine(curl);
    }
}
```

## Without HttpRequestMessage

```csharp
using System;
using System.Net.Http;
using System.Text;
using HttpClientToCurl;

class Program
{
    static void Main()
    {
     var requestObject = new { name = "sara", requestId = 10001001, amount = 20000 };

     JsonContent jsonContent = JsonContent.Create(requestObject);

     var requestUri = "api/test";
     HttpRequestHeaders httpRequestHeaders = new HttpRequestMessage().Headers;
     httpRequestHeaders.Add("Authorization", "Bearer 4797c126-3f8a-454a-aff1-96c0220dae61");

     using var httpClient = new HttpClient();
     httpClient.BaseAddress = new Uri("http://localhost:1213/v1/");

     string curl= httpClient.GenerateCurlInString(
     HttpMethod.Post, requestUri, httpRequestHeaders, jsonContent);
        Console.WriteLine("Generated curl command:\n");
        Console.WriteLine(curl);
    }
}
```
## Without HttpRequestMessage and RequestUri

```csharp
using System;
using System.Net.Http;
using System.Text;
using HttpClientToCurl;

class Program
{
    static void Main()
    {
     var requestObject = new { name = "sara", requestId = 10001001, amount = 20000, };

     JsonContent jsonContent = JsonContent.Create(requestObject);

     HttpRequestHeaders httpRequestHeaders = new HttpRequestMessage().Headers;
     httpRequestHeaders.Add("Authorization", "Bearer 4797c126-3f8a-454a-aff1-96c0220dae61");

     using var httpClient = new HttpClient();
     httpClient.BaseAddress = new Uri("http://localhost:1213/v1/");


     string curl= httpClient.GenerateCurlInString(
     httpMethod: HttpMethod.Post, httpRequestHeaders: httpRequestHeaders, httpContent: jsonContent, requestUri: string.Empty);

     Console.WriteLine("Generated curl command:\n");
     Console.WriteLine(curl);
    }
}
```
## Without HttpRequestMessage and Headers

```csharp
using System;
using System.Net.Http;
using System.Text;
using HttpClientToCurl;

class Program
{
    static void Main()
    {
     var requestObject = new { name = "sara", requestId = 10001001, amount = 20000, };

     JsonContent jsonContent = JsonContent.Create(requestObject);

     var requestUri = "api/test";

     using var httpClient = new HttpClient();
     httpClient.BaseAddress = new Uri("http://localhost:1213/v1/");

     string curl = httpClient.GenerateCurlInString(
     httpMethod: HttpMethod.Post, requestUri: requestUri, httpContent: jsonContent);

     Console.WriteLine("Generated curl command:\n");
     Console.WriteLine(curl);
    }
}
```