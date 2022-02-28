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
<summary>Get Detailed javac Linter Output</summary>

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