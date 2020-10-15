The following clients are available inside Cucumber-JUtils:
- HTTP client
- SQL clients (MySQL, PostgreSQL, Sybase, etc -> depending on the sql driver you configure)
- Shell and Jsch clients

These clients are actually wrappers over other third-party clients and are designed to be easier to use: 
    
#### HTTP Client example:  
```java
HttpClient client = new HttpClient.Builder()
                .address("http://example.com")
                .path("/user/")
                .method(Method.POST)
                .addHeader("auth", "authCode")
                .addQueryParam("host","google.ro")
                .entity("{\"a\":\"some json value\"}")
                .build();
HttpResponse response = client.execute();
String responseAsString = EntityUtils.toString(response.getEntity());
```