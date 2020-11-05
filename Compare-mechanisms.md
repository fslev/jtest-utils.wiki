## 1. Compare objects
Two objects are compared by using 4 types of matching mechanisms, in this order:
- If objects are JSONs, then compare
- If objects are XMLs, then compare
- If expected object is a String and contains valid regular expressions then match with the actual object
- If any of the matching mechanisms from above cannot be applied, then objects are compared using equals().

### Matching mechanisms 
The following types of matching mechanisms are supported:
* ### Objects
Objects are matched using the following comparison flow:
```
  if objects are JSONs then match  
  |_ if not, if objects are XMLs then match  
     |_ if not, match objects as simple Strings  
``` 
```java
String expected = "{\"!b\":val1\",\"a\":\"val2\"}";
String actual = "{\"a\":\"val2\",\"c\":\"val1\"}";
ObjectMatcher.match("Some message",expected, actual); //comparison passes
```

* ### JSONs (String, JsonNode) via [**json-compare**](https://github.com/fslev/json-compare)
```java
String expected = "{\"!b\":val1\",\"a\":\"val2\"}";
String actual = "{\"a\":\"val2\",\"c\":\"val1\"}";
ObjectMatcher.matchJson("Some message",expected, actual); //comparison passes
```
* ### JSON convertible Java objects  
     
```java
List<String> expected = Arrays.asList(new String[]{"a", "b", "c", ".*"});
List<String> actual = Arrays.asList(new String[]{"c", "a", "c", "b"});
ObjectMatcher.matchJson("Some message",expected, actual); //comparison passes
```   
* ### XMLs via [**xml-unit**](https://github.com/xmlunit/xmlunit)
```java
String expected = "<struct><int a=1>some .* text</int><boolean>false</boolean></struct>";
String actual = "<struct><int a=1>some dummy text</int><boolean>false</boolean></struct>";
ObjectMatcher.matchXml("Some message",expected, actual); //comparison passes
```      
* ### Strings, using regex support   
```java
String expected = "some .* text";
String actual = "some dummy text";
ObjectMatcher.matchString("Some message",expected, actual); //comparison passes
```  
* ### equals() 
(expected contains an invalid regex and pattern cannot compile. Thus, objects are compared using the equals method) 
```java
String expected = "some [dummy text";
String actual = "some [dummy text";
ObjectMatcher.matchString("Some message",expected, actual); //comparison passes
```  

## 2. Poll and compare
Compare until condition is met or until timeout:
```java
   public static Map<String, Object> pollAndMatch(String message, Object expected, Supplier<Object> actualObjectSupplier, Integer pollDurationInSeconds,Long pollIntervalInMillis, Double exponentialBackOff, MatchCondition... matchConditions) 
```
Example:
```java
// Compare every 1000 millis until generated random number is 3 or until the timeout of 10s is reached  
int expected = 3;
ObjectMatcher.pollAndMatch("Comparison failed", expected, () -> generateRandomNumber(), 30, 3000, 1.0);
```
## 3. Compare HTTP response
```
    public static <T extends HttpResponse> Map<String, Object> matchHttpResponse(String message, Object expected, T actual, MatchCondition... matchConditions)
```
This is a special type of comparison. It matches the org.apache.http.HttpResponse with an expected object which has the following JSON format:
```
{
  "status": "<text>" | number,
  "headers": {<jsonObject>},
  "reason": "<text>",
  "body": "<text>" | [<jsonArray>] | {<jsonObject>}
}
```
Example:
```java
CloseableHttpResponse response = builder.build().execute();
ObjectMatcher.matchHttpResponse("Failed comparison", "{\"status\": 200, \"body\" : {\"text\": \"lorem ipsum\"}}", response);
```
Each HTTP response field (status, headers, body, reason) is matched using the compare mechanisms from above.

## 4. Matching conditions
The following match conditions can be used while comparing two objects:
```java
public enum MatchCondition {
    JSON_NON_EXTENSIBLE_OBJECT,
    JSON_NON_EXTENSIBLE_ARRAY,
    JSON_STRICT_ORDER_ARRAY,
    XML_CHILD_NODELIST_LENGTH,
    XML_CHILD_NODELIST_SEQUENCE,
    XML_ELEMENT_NUM_ATTRIBUTES,
    DO_NOT_MATCH,
    DO_NOT_MATCH_HTTP_RESPONSE_BY_STATUS,
    DO_NOT_MATCH_HTTP_RESPONSE_BY_BODY,
    DO_NOT_MATCH_HTTP_RESPONSE_BY_HEADERS,
    DO_NOT_MATCH_HTTP_RESPONSE_BY_REASON
}
```
Example:
```java
String expected = "{\"a\":\"val2\"}";
String actual = "{\"a\":\"val2\",\"c\":\"val1\"}";
ObjectMatcher.match("message", expected, actual, MatchCondition.JSON_NON_EXTENSIBLE_OBJECT); //comparison fails
ObjectMatcher.match("message", expected, actual, MatchCondition.JSON_NON_EXTENSIBLE_OBJECT, MatchCondition.DO_NOT_MATCH); //comparison passes
```