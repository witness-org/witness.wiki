This page represents a collection of useful code snippets, step-by-step-guides, commands or short explanations for common tasks.

It is also useful to document rarely needed tasks which have been difficult to find out how to conduct.

<details>
<summary>Generate Dart JSON Stubs for Models</summary>

Source: https://flutter.dev/docs/development/data-and-backend/json#running-the-code-generation-utility

**Run once:** 
`flutter pub run build_runner build --delete-conflicting-outputs`  

**Run continuously on changes with a file system watcher:**  
`flutter pub run build_runner watch --delete-conflicting-outputs`

Note: The optional `--delete-conflicting-outputs` flag makes that files that have previously been generated are automatically overwritten when re-running the tool. By default, for safety reasons, the tool does not overwrite pre-existing generated files from previous sessions. This flag disables this safety mechanism.

</details>

<details>
<summary>Postman Request for Obtaining JWT</summary>

Sometimes, one may want to create an ID token (JWT) for HTTP Bearer authentication without starting up the client and letting it display the current one (e.g. for pure backend development and authentication via Swagger UI). The request below can be saved as JSON file, imported into Postman as collection and used to generate such tokens via Firebase's Web API.

<details>
<summary>`witness_getToken.postman_collection.json`</summary>

```json
{
	"info": {
		"_postman_id": "18e99524-66e5-461a-ae2f-50da56a71bd9",
		"name": "witness",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
	},
	"item": [
		{
			"name": "GetToken",
			"request": {
				"auth": {
					"type": "noauth"
				},
				"method": "POST",
				"header": [],
				"body": {
					"mode": "raw",
					"raw": "{\r\n    \"email\": \"admin@witness.com\",\r\n    \"password\": \"adminadmin\",\r\n    \"returnSecureToken\": true\r\n}",
					"options": {
						"raw": {
							"language": "json"
						}
					}
				},
				"url": {
					"raw": "https://identitytoolkit.googleapis.com/v1/accounts:signInWithPassword?key={{Web API Key}}",
					"protocol": "https",
					"host": [
						"identitytoolkit",
						"googleapis",
						"com"
					],
					"path": [
						"v1",
						"accounts:signInWithPassword"
					],
					"query": [
						{
							"key": "key",
							"value": "{{Web API Key}}"
						}
					]
				},
				"description": "Returns authentication data (tokens etc.) based on the email and password from the request body.\n\nIMPORTANT: The JWT to be used for making requests is contained in the 'idToken' response field.\n\nSource API Documentation: https://firebase.google.com/docs/reference/rest/auth?authuser=1#section-sign-in-email-password"
			},
			"response": []
		}
	],
	"event": [
		{
			"listen": "prerequest",
			"script": {
				"type": "text/javascript",
				"exec": [
					""
				]
			}
		},
		{
			"listen": "test",
			"script": {
				"type": "text/javascript",
				"exec": [
					""
				]
			}
		}
	],
	"variable": [
		{
			"key": "Web API Key",
			"value": "unknown"
		}
	]
}
```

**Note:** This request uses a collection-specific variable `Web API Key` (denoted by `{{Web API Key}``). For security reason, this public snippet has the variable value set to `unknown`. Authorized developers should replace this variable value by the correct web API key of the Firebase development environment via the Postman UI.

</details>

</details>

<details>
<summary>Get Detailed javac Linter Output</summary>

`javac` might print some output along the lines of "...recompile with `-Xlint:unchecked`" for further details. IntelliJ's default mechanism to do so (specifying "additional build parameters" in the options) only works for "pure" Java projects. In maven, this has to be configured in the `pom.xml`. In our project, we would have to adjust the `<compilerArgs>` section of the `maven-compiler-plugin` as follows:

```xml
<compilerArgs>
    <compilerArg>
        -Amapstruct.defaultComponentModel=spring
    </compilerArg>
    <compilerArg>
        -Xlint:unchecked
    </compilerArg>
</compilerArgs>
```

</details>

<details>
<summary>Suppress Checkstyle Checks in Code</summary>

Sometimes, not entire files or packages need to be excluded from `Checkstyle` analysis, but only certain lines of code or certain elements (field, method).

There are two ways to exclude specific code elements from analysis.

1. `SuppressWarnings` annotation  
The example below shows how to disable the `Checkstyle` rule `MatchXPath` for a field declaration.

```java
@OneToMany(targetEntity = SetLog.class, mappedBy = "exerciseLog", cascade = CascadeType.ALL, fetch = FetchType.LAZY, orphanRemoval = true)
@Setter(AccessLevel.NONE)
@NotNull
@Builder.Default
@ToString.Exclude
@SuppressWarnings("checkstyle:MatchXpath")
private List<SetLog> setLogs = new ArrayList<>();
```

2. via special comments  
For more fine-tuned suppressions (e.g. spanning over multiple methods or only parts of a method body), there is also the possibility to turn a rule off (and later on again) explicitly:

```java
// CHECKSTYLE.OFF: MatchXpath (false-positive "use var" warning)
private static final ObjectMapper defaultDeserializer = new ObjectMapper();
// CHECKSTYLE.ON: MatchXpath
```
The concrete syntax for disabling checks is defined in the configuration of the `SuppressionCommentFilter` module in `checkstyle.xml`

</details>