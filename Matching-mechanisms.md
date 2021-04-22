# Matching mechanisms 
The following types of matching mechanisms are supported:

* ### Match objects
Two objects are matched by using three types of matching mechanisms, in this order:
- If objects are JSONs, then match
- If objects are XMLs, then match
- Otherwise, match objects as Strings using java.util.regex.Matcher.

```
  if objects are JSONs then match  
  |_ if not, if objects are XMLs then match  
     |_ if not, convert objects to Strings and match them using java.util.regex.Matcher.matches()
``` 
```java
String expected = "{\"!b\":val1\",\"a\":\"val2\"}";
String actual = "{\"a\":\"val2\",\"c\":\"val1\"}";
ObjectMatcher.match("Some message",expected, actual); //comparison passes
```

* ### Match JSON objects
Based on [**json-compare**](https://github.com/fslev/json-compare)
```java
String expected = "{\"!b\":val1\",\"a\":\"val2\"}";
String actual = "{\"a\":\"val2\",\"c\":\"val1\"}";
ObjectMatcher.matchJson("Some message",expected, actual); //comparison passes
```
* ### Match JSON convertible objects  
     
```java
List<String> expected = Arrays.asList(new String[]{"a", "b", "c", ".*"});
List<String> actual = Arrays.asList(new String[]{"c", "a", "c", "b"});
ObjectMatcher.matchJson("Some message",expected, actual); //comparison passes
```   
* ### Match XML objects
Based on [**xml-unit**](https://github.com/xmlunit/xmlunit)
```java
String expected = "<struct><int a=1>some .* text</int><boolean>false</boolean></struct>";
String actual = "<struct><int a=1>some dummy text</int><boolean>false</boolean></struct>";
ObjectMatcher.matchXml("Some message",expected, actual); //comparison passes
```      
* ### Match Strings, using regex support  
JSON and XML matching mechanisms also rely on this mechanism for matching strings with regular expressions.   
```java
String expected = "some .* text";
String actual = "some dummy text";
ObjectMatcher.matchString("Some message",expected, actual); //comparison passes
```  
The following regex modifiers are activated by default: case insensitivity (?i), dot all (?s) and multi line (?m).  
In order to deactivate them, use their corresponding inline modifiers: (?-i) , (?-s) and/or (?-m).  
#### _Example_:
```java
ObjectMatcher.matchString(null,"lorem", "Lorem"); //comparison passes
ObjectMatcher.matchString(null,"(?-i)lorem", "Lorem"); //comparison fails
ObjectMatcher.matchString(null,"(?-i)Lorem", "Lorem"); //comparison passes
``` 

* ### .equals() 
(expected contains an invalid regex and pattern cannot compile. Thus, objects are compared using the equals method) 
```java
String expected = "some [dummy text";
String actual = "some [dummy text";
ObjectMatcher.matchString("Some message",expected, actual); //comparison passes
```  
* ###  Match HTTP Response objects
```
    public static <T extends HttpResponse> Map<String, Object> matchHttpResponse(String message, Object expected, T actual, MatchCondition... matchConditions)
```
This is a special type of comparison. It matches the org.apache.http.HttpResponse with an expected object which has the following JSON format:
```
{
  "status": "<text>" | number,
  "headers": [{"name":"value"}, ...],
  "reason": "<text>",
  "body": "<text>" | [<jsonArray>] | {<jsonObject>}
}
```
Example:
```java
CloseableHttpResponse response = builder.build().execute();
ObjectMatcher.matchHttpResponse("Failed comparison", "{\"status\": 200, \"body\" : {\"text\": \"lorem ipsum\"}}", response);
```
HTTP response status and reason are matched using the String matching mechanism.  
HTTP response headers are matched using the JSON matching mechanism.  
HTTP response body/entity is matched using the generic object matching mechanism (if entity is JSON, then match as JSON, if XML, then apply the XML matching mechanism, otherwise match as simple String).


# Polling until successful match
Match until condition is met or until timeout:
```java
   public static Map<String, Object> match(String message, Object expected, Supplier<Object> actualObjectSupplier, Integer pollingDurationSeconds,Long pollingIntervalMillis, Double exponentialBackOff, MatchCondition... matchConditions) 
```
Example:
```java
// Compare every 1000 millis until generated random number is 3 or until the timeout of 10s is reached  
int expected = 3;
ObjectMatcher.match("Comparison failed", expected, () -> generateRandomNumber(), 30, 3000, 1.0);
```

# Matching conditions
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
# Capture groups
Expected object may contain capture groups delimited by **_~[_** and **_]_**.
```java
String expected = "~[prop1],\n This is a ~[prop2]\n ~[prop3]!";
String actual = "Hello,\n This is a world of many nations \n And 7 continents...!";
Map<String, Object> props = ObjectMatcher.match(null, expected, actual);
assertEquals("Hello", props.get("prop1"));
assertEquals("world of many nations ", props.get("prop2"));
assertEquals("And 7 continents...", props.get("prop3"));

expected = "{\"a\":\"~[val]\"}";
actual = "{\"b\":true,\"a\":2}";
props = ObjectMatcher.match(null, expected, actual);
assertEquals(2, props.get("val"));
```