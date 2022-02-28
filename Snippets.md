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
