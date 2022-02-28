## Context

We aim to implement our project in a fairly traditional server-client fashion. Regarding vertical distribution, we want the server(s) to have as much control as possible, i.e. it should contain (mostly) all of the feature-relevant business logic (application, database, service provider for data access).

Clients are responsible for the UI layer ("Frontend") and should be implemented as easily as possible such that they (mostly) consist platform dependent code and service consumers. That way, the general architecture should be extensible in the sense that (custom) clients for other platforms can be added later on without much hassle, without duplicating business or domain logic (code).

The document at hand explains the approach we pursued to come to a conclusion as to which frontend technology we want to choose.

## Procedure

We have conducted a market research in order to become aware of the options that are available to us. In general, our goal is to provide a mobile (Android) app - for the purpose of easy portability, a web app would also be nice; everything else is a bonus. The following potentially viable candidates have been determined (other alternatives were not eligible for us):

- **Ionic/Cordova**
  - converts web apps to mobile applications (hybrid approach)
  - almost no learning effort because of previous knowledge in web/JS frameworks
  - potentially slow and subpar support of native features
- **.NET Maui**
  - single codebase approach by Microsoft heavily utilizing the .NET stack (backend could be implemented on top of the same framework with C#)
  - compiles to native mobile, iOS and Windows apps
  - still in preview-phase, no stable version
  - possibly not mature enough and not suitable for bigger project (no empirical values)
- **React Native**
  - uses React, a well-known web framework, to create native apps
  - heavy use of JavaScript
- **Flutter**
  - provides its own virtual machine on top of Dart
  - does not make use of platform dependent primitives, but "controls every pixel you see"
  - was up-and-coming in the last years and has gained traction massively -> reached a stable phase

After careful consideration, we discarded Ionic because its popularity has been in decline for the past few years. Additionally, we did not want to be at risk of not being able to implement a certain feature later down the line due to native functionality that would simply not be possible with a transpiled web app.

Despite its promising and interesting premise of having only one codebase for mobile and desktop platforms as well as the ability to design and implement the backend in the same base and technology, we want to refrain from using .NET Maui due to it still being in the preview phase and a bit experimental.

Since at some point, comparing "pros and cons" lists is not sufficient anymore, we decided to implement a small proof of concept app in both React native and Flutter. Afterwards, we could compare our experience with respect to various points of view. Based on these collected information, we would be able to make an informed decision whether we want to choose React Native or Flutter. At this point, we'd also like to refer to issue https://reset.inso.tuwien.ac.at/repo/praktika/fitnessapp/-/issues/3, which defines the aspects to be assess by.

## Evaluation: React Native

### Analysis

- **(initial) setup**
  - installation of SDK, tools, ...
    - requirements: NodeJS, NPM
    - straight-forward installation
  - setup of IDE
    - Android Studio or IntelliJ IDEA
    - setup of emulator needed
  - process of project creation
    - either with [Expo](https://docs.expo.dev/get-started/create-a-new-app/) (more options) or `create-react-native-app` (needs to be installed with npm), both create basic application, quite straight-forward
- **development experience**
  - debugging, hot reload, ...
    - hard to debug; as always, NPM doesn't really produce helpful error messages
    - hot reload works well
  - documentation (amount, quality)
    - official docs are satisfactory
    - external libraries often don't provide extensive (or even sufficient) documentation
  - extensibility (packages, libraries...) - is there a (monitored) repository similar to npm? are there curated packages, official libraries?
    - variety of libraries in npm
- **presentational aspects**
   - Does the technology aid in or prevent from presenting the product during an intermediary meeting?
     - Yes, it is also theoretically possible to view the web UI, Android app and iOS app (if preferred, in an emulator) all at once.
- **UI aspects**
  - typical navigation methods - tabs, hamburger menu, ...
    - tabs and Android drawer "included"
  - buttons, input (processing), ...
    - yes
  - important: customizable calendar view for workout tracking (one of the main UI elements)
    - dependency on external library
- **testing**
   - unit tests with Jest, external libraries for component tests
- **interaction with other interfaces and standards**
   - most important protocols/technologies: HTTP/REST, JSON (serialization), gRPC, Websockets
     - HTTP requests and Websockets supported, external library for gRPC
- **native or potentially deal-breaking functionality**
  - push notifications
     - tedious to implement (little documentation), dependency on library
  - maybe have a look at file picker mechanisms
     - dependency on external library
- **how to export the code to a deliverable**
  - Android: .apk file
     - creation of AAB with Gradle
  - Webapp: javascript + html + css that can be statically served (e.g. via `python3 -m http.server 8000`)
     - requires external library

## Evaluation: Flutter

### Analysis

- **(initial) setup**
  - installation of SDK, tools, ...
    - The initial setup is the one not-so-smooth aspect of Flutter. You have a hard dependency on Android Studio, need to set environment variables manually, set up Android SDK/emulators and your phone (enable USB debugging, .apk sideload etc.). However, it is not that bad, tools like `flutter doctor --verbose` give you immediate feedback on whether everything is set up correctly. It's just not as easy as executing an installer.
  - setup of IDE
    - You can choose between Android Studio, VS Code and IntelliJ. After installing the Dart and Flutter plugins, everything just works out of the box - there was not configuration possible, running the apps to different targets (emulator, physical phone, web browser) just works.
  - process of project creation
    - Can be conveniently done via the `flutter` CLI with `flutter create` or via IntelliJ/Android Studio.
- **development experience**
  - debugging, hot reload, ...
    - There is a very solid debugging experience with IntelliJ's debugger, very similar to when developing in Java. Hot reload (and hot restart for when structural changes have been done) works without any configuration issues.
  - separation of UI from business logic (easily) feasible
    - Yes, possible. The amount of separation (different file, methods, classes) can be chosen by the developer. However, it is best practice that Widgets (UI elements) are as self-contained as possible, i.e. rather have top-level functions in a file or instance methods in a class or multiple classes in one file (which is meant for _one_ widget).
  - documentation (amount, quality) 
    - Fantastic documentation. Extensive, many examples and integration in the IDE. Tutorials from official sources and community (medium, Youtube, ...).
  - extensibility (packages, libraries...) - is there a (monitored) repository similar to npm? are there curated packages, official libraries?
    - Yes. Although there are many "official" libraries which are also showcased on the website, there is also https://pub.dev/.
  - learning curve
    - Even though Flutter is a completely different technology and one has to look up quite a lot of things and has to get behind the (design) philosophy of the Flutter ecosystem, it is rather easy to learn.
- **presentational aspects**
  - Does the technology aid in or prevent from presenting the product during an intermediary meeting?
    - Yes, Android emulators work perfectly for this case. Also a web target could be used to run it in the browser.
- **UI aspects**
  - typical navigation methods - tabs, hamburger menu, ...
    - Yes.
  - buttons, input (processing), ...
    - Yes.
  - important: customizable calendar view for workout tracking (one of the main UI elements)
    - Yes.
- **testing**
  - is it possible? are there testing frameworks that are convenient to use?
    - Yes, Flutter comes with a testing framework for unit as well as integration tests.
  - is there nice IDE integration?
    - Yes, IntelliJ supports the testing framework perfectly fine. With the `Flutter enhancement suite` plugin, you even have coverage metrics available.
  - how cumbersome is it to write tests?
    - Hard to say because I do not have much experience in UI testing, but it seems to be okay. But things like mocking are all possible, so the framework should be quite powerful and acceptable to use.
- **interaction with other interfaces and standards**
  - most important protocols/technologies: HTTP/REST, JSON (serialization), gRPC, Websockets
    - There are (built-in) libraries, (official) tutorials for all of that.
- **native or potentially deal-breaking functionality**
  - push notifications
    - Is a less basic feature than expected and there are less options than expected, but it definitely is possible.
  - maybe have a look at file picker mechanisms
    - Not implemented in this PoC, but it definitely is possible.
- **how to export the code to a deliverable**
  - Android: .apk file
    - `flutter build apk` -> output in `<projectDirectory>/build/app/outputs/flutter-apk/app-release.apk`
  - Webapp: javascript + html + css that can be statically served (e.g. via `python3 -m http.server 8000`)
    - `flutter build web` -> output in `<projectDirectory>/build/web`
  - (Desktop: OS-dependent executable - not really planned due to webapp, but if we can get it cheaply, very nice!)
    - is also possible, but desktop targeting is still in experimental phase

### Screenshots

The app consists of three pages that can be navigated using a side menu ("hamburger menu"). They each exemplify different typical mobile app features: tabbed navigation, a calendar view (important for our use case), overlays, asynchronous JSON loading/parsing and (local) notifications. The GIF below shows all of those features.

**Full Android Showcase**  
![image](https://user-images.githubusercontent.com/40166342/155990702-17834564-811f-47a7-8530-bf7b89ee229b.gif)

**Notification With Picture**  
![image](https://user-images.githubusercontent.com/40166342/155990788-b0a2d00d-2c76-4f5c-b9d4-a4cff18c84a7.png)

**Web Sample**  
Started with `flutter run -d chrome --web-renderer html`. I need to use the HTML web renderer because with the recommended default (`canvaskit`), the images on the second tab page (Http/Json) cannot be loaded due to CORS restrictions.

![image](https://user-images.githubusercontent.com/40166342/155990824-c44409d7-49a5-482c-b577-5f53c73c8b0e.png)

Note: Notifications do not work on web (obviously, since they are Android/iOS specific), but since one can query the current platform during runtime, one could easily fall back to another means of notification (e.g. simple snackbkar or nothing at all), however that is implemented in this app.

### Source Files

The project was bootstrapped using the following command: `flutter create --project-name="flutter_demo_app" --description="Flutter Demo App" --org="csproj.fitnessapp.flutterdemo" FlutterDemoApp`

[FlutterDemoApp_src.zip](https://github.com/witness-org/witness/files/8153607/FlutterDemoApp_src.zip)  
[flutter_complete_guide.zip](https://github.com/witness-org/witness/files/8153609/flutter_complete_guide.zip) (demo app from https://www.youtube.com/watch?v=x0uinJvhNxI with the basic concepts and simpler app to check setup and try out things)

#### Binaries
**APK**  
- built with `flutter build apk --release` from sources
- transfer to phone (from `build/app/outputs/flutter-apk/app-release.apk`) and install
  - could also be done by plugging in phone (verify that is is found with `flutter devices`)
  - then `flutter install` and choose your phone
- run app
- not attached because generated apk is too big for GitLab wiki

**Web App**  
- built with `flutter build web --release --web-renderer html`
- served with `python python -m http.server 8000` from the `build/web/` directory
- accessed at `localhost:8000` via the web browser

[FlutterDemoApp_bin_web.zip](https://github.com/witness-org/witness/files/8153612/FlutterDemoApp_bin_web.zip)

## Decision

Although the report of the analysis of both options, if compared point-by-point, seem relatively balanced, the perceived experience is substantially more satisfactory with Flutter. This stems mainly from the compiled, statically typed and modern programming language Dart. Furthermore, the UI design philosophy and technology seems much ore appealing to us than HTML and CSS. Finally, the error messages provided by Flutter and its package repository just seem a bit nicer overall.

Therefore, we have decided to go with Flutter as a frontend technology.