The Flutter framework, along with its programming language Dart, follows a simple philosophy regarding code style: uniformity. Utilities such as `dartfmt` format the code using built-in rules and, _by design_, do not offer (many) configuration options.

We embrace this mindset and make use of `dartfmt` (which is the standard auto-format utility invoked by the `IntelliJ` Flutter/Dart plugin). However, this does not automatically guarantee uniform code formatting. Developers are able to influence the way the widget tree is formatted by inserting commas (`,`) at the end of a line.

The image below shows a widget tree that adheres to the coding style guidelines set for our project. It stems form an exemplary app whose source code is attached at the bottom of this document.

![image](https://user-images.githubusercontent.com/40166342/155991923-e2d66a42-6311-4c78-afc2-f40e9ededdaf.png)

The code depicted above is correct because it complies with the following rules:

1. properties with a constant, literal or scalar value are inline (`mainAxisAlignment: MainAxisAlignment.start` or `fontSize: 16`)
2. properties that expect a list are split into multiple lines, each entry starting a new line (`children: [\n item1,\n item2,\n ]`) - exceptions: there is only one list element or we are not building a widget tree (e.g. method arguments could be more readable with in-line lists)
3. properties which take an object that **does not** contain nested objects are stated in one line (`child: Text(tx.amount.toString())` or `padding: EdgeInsets.all(10)` or `EdgeInsets.symmetric(vertical: 10, horizontal: 15)`)
4. properties which take an object that **does** contain nested objects are stated on separate lines (`decoration: BoxDecoration(\n border: Border.all(color: Colors.purple, width: 2),\n )`)
5. A comma may be inserted that should _not_ be there according to rules 1.-4. if otherwise the line would be longer than 150 characters.

Below are some images visualizing different manifestations of the very same widget tree, but with different comma placements causing the deviation. The expandable elements also contain explanations as to why the respective code is not formatted correctly.

<details>
<summary>Violation of rule 2</summary>

![image](https://user-images.githubusercontent.com/40166342/155991956-af67411d-ad7b-493f-8717-bee15707828b.png)

_(Note: In order to make this example more expressive, the `TextDecoration` elements of the `Text` controls were removed)_

The marked part is formatted incorrectly.

* according to rule 2, the list value of this `children` property should be split onto multiple lines
* a trailing comma after the second `Text` control (`Text(tx.date.toString())`) ought to be inserted

</details>

<details>
<summary>Violation of rule 3</summary>

![image](https://user-images.githubusercontent.com/40166342/155991979-686a8f60-4a18-45e5-b2af-e28ab2d29922.png)

The marked part is formatted incorrectly.

* according to rule 3, this object that does not contain a nested object should be displayed on one line
* since the length of the line would not exceed 150, rule 5 does not apply
* the trailing comma in `horizontal: 15,` ought to be removed

</details>

<details>
<summary>Violation of rule 4</summary>

![image](https://user-images.githubusercontent.com/40166342/155992005-40a413c5-95f8-484a-94c7-6d1b59eb86ac.png)

The marked part is formatted incorrectly.

* according to rule 4, this object that does contain a nested object should not be displayed on one line
* a trailing comma after `Border.all(color: Colors.purple, width: 2)` ought to be inserted such that autoformat fixes error

</details>

Furthermore, for string literals, we prefer the single-quote approach (`'text'` instead of `"text"`).

We use _absolute_ imports instead of relative imports, e.g. `import 'package:personal_expenses/models/transaction.dart';` instead of `import '../models/transaction.dart';`

As is convention, we prefer declaring variables with `var`, `final` and `const`, leveraging Dart's type inference, e.g. `final sum = 0.0` or `var sum = 0.0` instead of `final double sum = 0.0` or `double sum = 0.0`.

Widgets should not take up more than about 80-100 lines. For performance reasons, in these cases, a subtree of the widget tree - preferably one that tends to change more frequently - should be extracted into a new library.

When defining formal parameters that represent functions, the optional parameter names are to be specified. For instance, instead of `foo(Bar Function(String) barGenerator)` use `foo(Bar Function(String text) barGenerator)`.

Note: Due to GitHub restrictions, we can only upload images. Therefore, manually download these files and change the extensions from `.png` to `.dart`.  
[main.dart](https://user-images.githubusercontent.com/40166342/155992141-9e2c047f-d016-4a67-946c-6d292f1ca252.png)  
[transaction.dart](https://user-images.githubusercontent.com/40166342/155992185-9eff5d25-2aee-447a-be84-d9015ffc1616.png)