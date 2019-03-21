# Getting data exposed from Sesam
We can expose the entities of a dataset in Sesam through an HTTP-endpoint and fetch them with a get-request.

## Exposing datasets in Sesam
To expose a dataset from Sesam we create an HTTP-endpoint pipe in our Sesam node. Below is the configuration for a pipe called "person-crm-endpoint", which exposes the dataset 'person-crm'. Replace the dataset in the source with the dataset you want data from. We recommend setting the ```_id``` of the pipe as "**name-of-dataset-endpoint**".
```
{
  "_id": "person-crm-endpoint",
  "type": "pipe",
  "source": {
    "type": "dataset",
    "dataset": "person-crm"
  },
  "sink": {
    "type": "http_endpoint"
  }
}
```

## Client side data fetching
To get hold of the data we exposed in our HTTP-endpoint we send HTTP Get-requests from our client. Provided below are templates for implementing this in Python, Java and C# .Net.

### Python
Requests for the entities exposed through the HTTP-endpoint can be done with Python's HTTP library Requests. We create a Python script that looks like this:

```
import requests

url = "https://datahub-**URL**.sesam.cloud/api/publishers/**person-crm-endpoint**/entities"
JWT = "**your-JWT-token**"

r = requests.get(url, headers={'Authorization': 'bearer '+JWT})
entities = r.text

print(entities)
```

### Java
We will use Apache HttpClient to create a GET request and will need the following Maven dependency:
```
<dependency>
            <groupId>org.apache.httpcomponents</groupId>
            <artifactId>httpclient</artifactId>
            <version>4.5.4</version>
        </dependency>
```
Our Java code:
```
package sesam;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import org.apache.http.HttpResponse;
import org.apache.http.client.methods.HttpGet;
import org.apache.http.impl.client.CloseableHttpClient;
import org.apache.http.impl.client.HttpClientBuilder;

public class ApacheHttpClientGet {

    public static void main(String[] args) throws IOException {

        String entities = getEntities();
        System.out.println(entities);
    }
    private static String getEntities() throws IOException {

        try (CloseableHttpClient client = HttpClientBuilder.create().build()) {

            String url = "https://datahub-**URL**.sesam.cloud/api/publishers/**person-crm-httpendpoint**/entities";
            String JWT = "**your-JWT-token**";

            HttpGet request = new HttpGet(url);
            request.addHeader("Authorization", "Bearer "+JWT);
            HttpResponse response = client.execute(request);

            if (response.getStatusLine().getStatusCode() != 200) {
                System.out.println("boo "+response.getStatusLine().getStatusCode()+" "+response.getStatusLine().getReasonPhrase());
                return null;
            }

            BufferedReader bufReader = new BufferedReader(new InputStreamReader(
                    response.getEntity().getContent()));

            return bufReader.readLine();
        }
    }
}
```

### C# .Net
```
using System;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Threading.Tasks;

namespace Sesam
{
   class Program
   {
       static void Main(string[] args)
       {
           var document = GetEntities().Result;
           Console.WriteLine($"Entities: {document}");
           Console.ReadLine();
       }

       private static async Task<String> GetEntities()
       {
           var url = "https://datahub-**URL**.sesam.cloud/";
           var apiUrl = $"/api/publishers/**person-crm-endpoint**/entities";
           string jwt = "**your-JWT-token**";

           using (var client = new HttpClient() { BaseAddress = new Uri(url) })
           {
               client.BaseAddress = new Uri(url);
               client.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
               client.DefaultRequestHeaders.Add("Authorization", $"Bearer {jwt}");

               using (var response = await client.GetAsync(apiUrl))
               {
                   if (response.StatusCode == System.Net.HttpStatusCode.OK)
                       return await response.Content.ReadAsStringAsync();

                   else return null;
               }
           }
       }
   }
}
```

### Adaptations
In this code we have to replace "your-sesam-datahub-url" with the URL of our Sesam datahub. This URL is found just below the sesam logo at the top-left corner of your browser when logged into your node in the Sesam portal. Then we replace the "person-crm-endpoint" part of the URL with the _id of the endpoint pipe we want data from. 

We also need to provide authorization to access the data in the HTTP-endpoint. Replace "your-JWT-token" with your JWT-token from your Sesam subscription. This token is not retrievable through Sesam, but you might have already stored it somewhere for later use. We can find our JWT-token inside our .syncconfig-files if we have previously created these to support storing Sesam-configs locally. If we don't have access to our existing JWTs, we can create a new one in the Sesam portal under "Subscription" -> "JWT".

Optionally we can add "?limit=x" or "?since=x" to the end of the URL in our get-call (e.g. https://your-sesam-datahub-url/api/publishers/person-crm-endpoint/entities?since=255). Limit specifies the maximum nuber of entities to get. Adding "since" will give you only the entities that have a higher value of "_updated" than the value you give "since".

Running this Python-script will store the entities from the endpoint in our request-object's text attribute as a json-formatted string. Replace "print(r.text)" with your own implementation to make use of the data.



DELETED

/* Please enter your sesam-api URL from sesam datahub.
           In this code you have to replace "datahub-URL.sesam.cloud" with the URL of our sesam datahub.
           This URL is found below the sesam logo at the top-left corner of your browser when logged into your node in the Sesam portal("api" text will go in next line).
           Then we replace the "sesam-pipe-data-endpoint" part of the URL with the _id of the endpoint pipe we want data from */
```
using System;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Threading.Tasks;

namespace Sesam
{
   class Program
   {
       static void Main(string[] args)
       {
           //Call the metehod
           var document = GetEntities().Result;
           Console.WriteLine($"Entities: {document}");
           Console.ReadLine();

       }

       private static async Task<String> GetEntities()
       {
           /* Please enter your sesam-api URL from sesam datahub.
           In this code you have to replace "datahub-URL.sesam.cloud" with the URL of our sesam datahub.
           This URL is found below the sesam logo at the top-left corner of your browser when logged into your node in the Sesam portal("api" text will go in next line).
           Then we replace the "sesam-pipe-data-endpoint" part of the URL with the _id of the endpoint pipe we want data from */
           var url = "https://datahub-URL.sesam.cloud/";
           var apiUrl = $"/api/publishers/sesam-pipe-data-endpoint/entities";

           string jwt = "your-JWT-token"; //Replace "your-JWT-token" with your JWT-token from your Sesam subscription.

           //With the JWT we can make calls to the rest service
           using (var client = new HttpClient() { BaseAddress = new Uri(url) })
           {
               client.BaseAddress = new Uri(url);
               client.DefaultRequestHeaders.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
               client.DefaultRequestHeaders.Add("Authorization", $"Bearer {jwt}");

               using (var response = await client.GetAsync(apiUrl))
               {
                   if (response.StatusCode == System.Net.HttpStatusCode.OK)
                       return await response.Content.ReadAsStringAsync();

                   else return null;
               }
           }
       }
   }
}
```