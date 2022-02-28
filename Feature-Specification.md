## High Priority
**API for Logging Workout From Scratch [#57](../issues/57)**
* log exercises that have been done as part of a workout
* create workouts from scratch
  * workout logs that adhere to the domain model (weight, bands, reps, RPE, optional comment)
* workout duration can be set separately
* workout "schemes" do not exist independently from a training program

**Log Workout From Scratch [#58](../issues/58)**
* use API
* one can log exercises (and possibly do other stuff in-between)
* create workout from scratch
  * no default values for weight, resistance bands, reps, RPE
  * optionally add comment
* it will be visualized in a calendar view
* set workout duration

**Log Workout From Training Program [#43](../issues/43)**
* one can log exercises (and possibly do other stuff in-between)
* get program workout from training program
  * suggests values for reps/time/distance and RPE that were entered during training program creation as default
  * optionally add comment
* it will be visualized in a calendar view
* set workout duration

**Copy Previously Logged Workout [#40](../issues/40)**
* one can copy a previously logged workout by selecting it in a calendar view
* all exercises and sets will be copied
* the workout is editable like a newly created workout

**Create New Exercise [#9](../issues/9)**
* consume API to create exercise
* for each exercise, it should be clear how sets can be logged
* add user interface in app for doing so

**Edit Exercise [#10](../issues/10)**
* edit exercise
* add user interface in app for doing so

**Create New Training Program [#13](../issues/13)**
* consume API to create program
* add user interface in app for doing so

**API for Creating New Training Program [#14](../issues/14)**
* backend infrastructure (database layout, service, public interface)
* a training program consists of multiple weeks
* assign name to training program
* a week consists of multiple days
  * weeks are not calendar weeks (no dates)
  * automatically assign number
  * optionally assign name
* a day consists of one (or multiple) workouts
  * automatically assign number
  * optionally assign name
* a workout consists of multiple exercises
* per exercise (and per set, if applicable):
  * set number of sets, number of reps
  * optionally set RPE
  * optionally set rest time between sets
  * optionally add comment
  * values above are set *for the training program*, not for the exercise itself

**Publish Exercise [#15](../issues/15)**
* choose visibility upon exercise creation (public/private)
  * private: only for me
  * public: visible for everyone
* published exercises are visible for other users in a separate view

**Utilize Published Exercises [#16](../issues/16)**
* in order to use an online exercise, the user has to explicitly download it first
* downloading an exercise automatically creates a new exercise that is equivalent to the remote exercise in the user's own profile; there is no connection to the online exercise

**Publish Training Program [#17](../issues/17)**
* choose visibility upon program creation (public/private)
  * private: only for me
  * public: visible for everyone
* published training programs are visible for other users in a separate view

**Utilize Published Training Program [#19](../issues/19)**
* in order to use an online training program, the user has to explicitly download it first
* when downloading a program, the user is asked to associate the exercises it contains with exercises they already own
  * if they associate an exercise from the remote program with an exercise they own, the remote one is replaced with the local one upon downloading
  * if they do not associate an exercise from the remote program with an exercise they own, the remote one is downloaded and created as a new exercise the user then owns

**User Management [#35](../issues/35)**
* management of user accounts that are registered to use the app (thus allowing synchronization functionalities)
* authenticate users with email + password
* use Firebase as authentication server only
  * Firebase exposes APIs to check if a certain token is valid that can be used to secure requests to our backend
  * there are also Flutter packages for Firebase integration
  * secure Spring Boot REST API using Firebase Spring security integration

## Medium Priority
**Localization for User Interface [#21](../issues/21)**
* do not use strings that are hardcoded in the source files to render the user interface
* should be stored somewhere else in resource tables or the like

**Statistics per Exercise [#24](../issues/24)**
* estimated 1RM (one rep maximum) based on common formula
* max weight
* max reps

**Exercise History [#25](../issues/25)**
* display all logs of an exercise
* logs should contain all information about sets, reps etc.

**Additional Login Options [#29](../issues/29)**
* support standard login options, additionally to basic authentication via email + password enabled by #35
  * Google
  * maybe Microsoft?
  * maybe Apple?

**Data Synchronization for Registered Users [#36](../issues/36)**
* if a user is logged into the app, personalized data (saved exercises, logged workouts, training programs, ...) should be synchronized with the server
* automatically at app startup and on demand

**Edit User Data [#44](../issues/44)**
* edit user data:
  * user name
  * birthday
  * sex
  * height
* add user interface in app for doing so

## Low Priority
**Delete Exercise [#52](../issues/52)**
* delete exercise
* add user interface in app for doing so

**Finer Publishing Granularity [#18](../issues/18)**
* distinguish not only between private and public
* one can choose from
  * share with everybody ("public")
  * share only with my followers
  * share with specific list of users
* privacy concern: users can define in their profile if they want to be "public users"
  * only public users can publish exercises and training programs
  * only public users are displayed when sharing a training program with specific users
  * nobody has a means to "find out" that a private user exists in the system

**Localization for Exercises [#26](../issues/26)**
* exercise names can be set by users - should be able to add exercise names in multiple languages
* add translations to (published) exercises retrospectively
  * specify language (one of the ones supported by the app) and translation

**German Translation for User Interface [#30](../issues/30)**
* localization capabilities introduced by #21 should be leveraged
* add German as second language
* the UI should offer the option to switch between English and German (e.g. in the Settings)

**Body Metrics Tracking [#22](../issues/22)**
* track weight, measurements (waist, biceps, chest etc.), maybe body fat percentage
* set date (and time?) of measurement entry
* visualize metrics
* calculate BMI

**Follow Other Users [#23](../issues/23)**
* users can follow other users
* when somebody a user follows does something (publish an exercise, training program, ...), they get a push notification

**Substitute Exercises [#20](../issues/20)**
* when creating exercising, one needs to set attributes that apply to the exercise and are used to determine substitutions
  * muscle (groups), biomechanics (horizontal/vertical, pull/push), ...
  * attributes should be chosen such that potential users can be expected to understand which ones to apply
  * the controlled vocabulary of attributes might serve as a basis for an ontology
* an exercise of a logged workout can be substituted
* multiple suggestions the user may choose from are presented
* if possible, display a reason for why the exercises are suggested

**Declare Substitute Exercises in Training Program [#42](../issues/42)**
* when creating/editing a training program, optionally define possible substitute exercises for exercises that are part of the training program
* substitute exercises should be "global" inside of a training program
* substitute exercises should be "local" to a specific training program so that different training programs stay completely independent from each other

**Delete User Account [#45](../issues/45)**
* delete own account
* all data related to the account should be deleted (logs, programs, exercises etc.)
* irreversible operation

**Export User Data [#46](../issues/46)**
* export all data related to a user account
  * saved programs
  * saved exercises
  * logs
  * saved measurements
* write to JSON file or something similar

**Import User Data [#47](../issues/47)**
* import all data related to a user account (from JSON file or something similar)
  * saved programs
  * saved exercises
  * logs
  * saved measurements
* imported data should be displayed and accessible in app