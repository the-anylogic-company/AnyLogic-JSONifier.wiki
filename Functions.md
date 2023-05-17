# Context

In the following sections, which are separated by groups of functions, function annotations are provided in the subheaders, with the body containing information about what it does and more information about the parameters and returned value. Some functions have examples.

The function annotations follow the format: `<return_type> <name>(<argument_type> <argument_name>...)`
* As a return type, `void` means there is no returned value
* As an argument type, `Object` means any type is valid
* As a type, `T` is used to represent a generic type (i.e., based on what you pass to it)

# (from object) To JSON functions

ℹ There is one "toJson" function that at least expects any object to convert to a JSON string. There are 4 variants of arguments, depending on whether you want "pretty printing" and/or if you want the output returned directly or written to a file.

## `String toJson(Object object)`

Converts the given object to JSON.<br> AnyLogic types have an implementation customized by this library.<br>

 * **Parameters:** `object` — Any data type that can be converted to JSON<br>
 * **Returns:** The JSON form of the given object, or `null` if an error was encountered

## `String toJson(Object object, boolean prettyprint)`

Converts the given object to JSON.<br> AnyLogic types have an implementation customized by this library.<br>

 * **Parameters:**
   * `object` — Any data type that can be converted to JSON<br>
   * `prettyprint` — Whether to output JSON in "pretty" format (with newlines, tabs, etc.)<br>
 * **Returns:** The JSON form of the given object, or `null` if an error was encountered

## `void toJson(Object object, String file)`

Converts the given object to JSON and write it to the given file (will overwrite it if it exists) without pretty printing.<br> AnyLogic types have an implementation customized by this library.<br>

 * **Parameters:**
   * `object` — Any data type that can be converted to JSON<br>
   * `file` — The path to the desried JSON output file; can be relative to the working directory

## `void toJson(Object object, boolean prettyprint, String file)`

Converts the given object to JSON and write it to a file (it will overwrite if it exists).<br> AnyLogic types have an implementation customized by this library.<br>

 * **Parameters:**
   * `object` — Any data type that can be converted to JSON<br>
   * `prettyprint` — Whether to output JSON in "pretty" format (with newlines, tabs, etc.)<br>
   * `file` — The path to the desired JSON output file; can be relative to the working directory

# From JSON (to object) functions

ℹ There are 3 named functions - "fromJson", "fromAgentJson", and "fromPopulationJson" - depending on whether converting to a standard Java type, single agent, or population of agents (respectively). All expect as input a JSON reference (String with JSON content or file reference) and the output type. Each have variants for customizing the reference within the JSON (i.e., [JSON pointers](https://gregsdennis.github.io/Manatee.Json/usage/pointer.html)) or, for the agent/population functions, whether you want the agent/population directly returned or added to an existing population.

## `T fromJson(String json, Class<T> clazz)`

Converts a JSON string to a POJO (i.e., not an AnyLogic-based class - namely agent or agent population types)

 * **Parameters:**
   * `json` — A JSON string to be converted <i>or</i> a path to a file with this information<br>
   * `clazz` — The class - specifically a standard Java type - to convert the provided string to<br>
 * **Returns:** The object of the specified type (or `null` if errors were encountered)

Example 1:
```java
List<Integer> nums = fromJson("[1, 2, 4, 8]", List.class);
```
Example 2:
```java
List<Integer> nums = fromJson("input_list.json", List.class);
```

## `T fromJson(String json, String pointer, Class<T> clazz)`

Converts a JSON string to a POJO (i.e., not an AnyLogic-based class - namely agent or agent population types)<br> 

 * **Parameters:**
   * `json` — A JSON string to be converted <i>or</i> a path to a file with this information<br>
   * `pointer` — A JSON pointer expression to identify the part of the string to convert; if null or empty, uses the json String directly<br>
   * `clazz` — The class - specifically a standard Java type - to convert the provided string to<br>
 * **Returns:** The object of the specified type (or `null` if errors were encountered)

Example 1: 
```java
List<Integer> nums = fromJson("{\"inputs\": {\"num_lists\": [ [0], [1, 2, 4, 8] ]}}", "/inputs/num_lists/1", List.class);
```
Example 2: 
```java
List<Integer> nums = fromJson("input_data.json", "/inputs/num_lists/1", List.class);
```

## `T fromAgentJson(String json, Class<T> clazz)`

Converts a JSON string of parameter mapping to an active agent, initialized from the root level agent.<br> This function will only work if called from the AnyLogic editor with the Jsonifier object created as an agent itself (i.e., not programmatically) or manually initialized by calling its `createAndStart` function.

 * **Parameters:**
   * `json` — A JSON string to be converted to an AL agent **or** a path to a file with this information<br>
   * `clazz` — The class of the AL agent type to convert the provided string to<br>
 * **Returns:** The agent of the specified type (or `null` if errors were encountered)

Example 1:
```java
Person p = fromAgentJson("{\"age\": 30, \"name\": \"Tyler\"}", Person.class);
```
Example 2:
```java
Person p = fromAgentJson("single_agent.json", Person.class);
```

## `T fromAgentJson(String json, Class<T> clazz, Agent anyAgent)`

Converts a JSON string of parameter mapping to an active/initialized agent.

 * **Parameters:**
   * `json` — A JSON string to be converted to an AL agent **or** a path to a file with this information<br>
   * `clazz` — The class of the AL agent type to convert the provided string to<br>
   * `anyAgent` — Literally any other active agent in your model; used to properly start the agent (you can use `this` to refer to the active agent you're calling it from).<br>
 * **Returns:** The agent of the specified type (or `null` if errors were encountered)

Example 1:
```java
Person p = fromAgentJson("{\"age\": 30, \"name\": \"Tyler\"}", Person.class, this);
```
Example 2:
```java
Person p = fromAgentJson("single_agent.json", Person.class, this);
```

## `T fromAgentJson(String json, Class<T> clazz, AgentArrayList population)`

Converts a JSON string of parameter mapping to an active/initialized agent<br> The agent will be added to the specified population.

 * **Parameters:**
   * `json` — A JSON string to be converted to an AL agent **or** a path to a file with this information<br>
   * `clazz` — The class of the AL agent type to convert the provided string to<br>
   * `population` — The population to add this agent to<br>
 * **Returns:** The agent of the specified type (or `null` if errors were encountered)

Example 1:
```java
fromAgentJson("{\"age\": 30, \"name\": \"Tyler\"}", Person.class, peoplePop);
```
Example 2:
```java
fromAgentJson("single_agent.json", Person.class, peoplePop);
```

## `T fromAgentJson(String json, String pointer, Class<T> clazz, Agent anyAgent)`

Converts a JSON string of parameter mapping to an active/initialized agent.

 * **Parameters:**
   * `json` — A JSON string to be converted to an AL agent **or** a path to a file with this information<br>
   * `pointer` — A JSON pointer expression to identify the part of the string to convert; if null or empty, uses the json String directly<br>
   * `clazz` — The class of the AL agent type to convert the provided string to<br>
   * `anyAgent` — Literally any other active agent in your model; used to properly start the agent (you can use `this` to refer to the active agent you're calling it from).<br>
 * **Returns:** The agent of the specified type (or `null` if errors were encountered)

Example 1: 
```java
Person p = fromAgentJson("{\"options\": [{\"age\": 21, \"name\": \"Paul\"}, {\"age\": 30, \"name\": \"Tyler\"}]}", "/options/1", Person.class, this);
```
Example 2: 
```java
Person p = fromAgentJson("person_data.json", "/options/1", Person.class, this);
```

## `T fromAgentJson(String json, String pointer, Class<T> clazz, AgentArrayList population)`

Converts a JSON string of parameter mapping to an active/initialized agent<br> The agent will be added to the specified population.

 * **Parameters:**
   * `json` — A JSON string to be converted to an AL agent **or** a path to a file with this information<br>
   * `pointer` — A JSON pointer expression to identify the part of the string to convert; if null or empty, uses the json String directly<br>
   * `clazz` — The class of the AL agent type to convert the provided string to<br>
   * `population` — The population to add this agent to<br>
 * **Returns:** The agent of the specified type (or `null` if errors were encountered)

Example 1:
```java
fromAgentJson("{\"options\": [{\"age\": 21, \"name\": \"Paul\"}, {\"age\": 30, \"name\": \"Tyler\"}]}", "/options/1", Person.class, peoplePop);
```
Example 2:
```java
fromAgentJson("person_data.json", "/options/1", Person.class, peoplePop);
```

## `ArrayList fromPopulationJson(String json, Class<T> agent_clazz, Agent anyAgent)`

A function specifically for converting the given JSON (an array of objects mapping parameter names to value) to an arraylist of agents.

 * **Parameters:**
   * `json` — A JSON string **or** a path to a file with this information<br>
   * `agent_clazz` — The class of the AL agent type<br>
   * `anyAgent` — Literally any other active agent in your model; used to properly start the agent (you can use `this` to refer to the active agent you're calling it from).<br>
 * **Returns:** ArrayList An ArrayList of the agents

Example 1:
```java
ArrayList<Person> pop = fromPopulationJson("[{\"age\": 21, \"name\": \"Paul\"}, {\"age\": 30, \"name\": \"Tyler\"}]", Person.class, this);
```
Example 2:
```java
ArrayList<Person> pop = fromPopulationJson("person_list.json", Person.class, this);
```

## `void fromPopulationJson(String json, Class<T> agent_clazz, AgentArrayList population)`

Converts a list of agents from JSON (specifically an array of objects mapping parameter names to value) and adds it to an existing population.

 * **Parameters:**
   * `json` — A valid JSON array **or** a path to a file with this information<br>
   * `agent_clazz` — The Java class for the agent type to convert to<br>
   * `population` — The population to add the agents to

Example 1:
```java
fromPopulationJson("[{\"age\": 21, \"name\": \"Paul\"}, {\"age\": 30, \"name\": \"Tyler\"}]", Person.class, peoplePop);
```
Example 2:
```java
fromPopulationJson("person_list.json", Person.class, peoplePop);
```

## `ArrayList fromPopulationJson(String json, String pointer, Class<T> agent_clazz, Agent anyAgent)`

A function specifically for converting the given JSON (an array of objects mapping parameter names to value) to an arraylist of agents.

 * **Parameters:**
   * `json` — A JSON string **or** a path to a file with this information<br>
   * `pointer` — A JSON pointer expression to identify the part of the string to convert; if null or empty, uses the json String directly<br>
   * `agent_clazz` — The class of the AL agent type<br>
   * `anyAgent` — Literally any other active agent in your model; used to properly start the agent (you can use `this` to refer to the active agent you're calling it from).<br>
 * **Returns:** ArrayList An ArrayList of the agents

Example 1:
```java
ArrayList<Person> pop = fromPopulationJson("{\"options\": [{\"age\": 21, \"name\": \"Paul\"}, {\"age\": 30, \"name\": \"Tyler\"}]}", "/options", Person.class, this);
```
Example 2:
```java
ArrayList<Person> pop = fromPopulationJson("person_data.json", "/options", Person.class, this);
```

## `void fromPopulationJson(String json, String pointer, Class<T> agent_clazz, AgentArrayList population)`

Converts a list of agents from JSON (specifically an array of objects mapping parameter names to value) and adds it to an existing population.

 * **Parameters:**
   * `json` — A valid JSON array **or** a path to a file with this information<br>
   * `pointer` — A JSON pointer expression to identify the part of the string to convert; if null or empty, uses the json String directly<br>
   * `agent_clazz` — The Java class for the agent type to convert to<br>
   * `population` — The population to add the agents to

Example 1:
```java
fromPopulationJson("{\"options": [{\"age\": 21, \"name\": \"Paul\"}, {\"age\": 30, \"name\": \"Tyler\"}]}", "/options", Person.class, peoplePop);
```
Example 2:
```java
fromPopulationJson("person_data.json", "/options", Person.class, peoplePop);
```

# Helper functions

ℹ These are general purpose functions used by the library and available to end users for convenience.

## `String readFile(String file)`

Read some content from a file.<br> Any errors will be printed to the console.<br>

 * **Parameters:** `file` — The path to a file on the local system to read<br>
 * **Returns:** The file content or null if the file was not found

## `void writeFile(String file, String content)`

Write some content to a file.<br> If the file already exists, content will be overridden.<br> Any errors will be printed to the console.<br>

 * **Parameters:**
   * `file` — The path to a file on the local system to write to<br>
   * `content` — The text to write to the file
