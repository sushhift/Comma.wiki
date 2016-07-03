Each time that you were in doubt about how to name a variable or something like that, check it out this section 😄

##Naming
**Resources:**  The project follow the convention of prefixing type:
* `activity_intro.xml`
* `fragment_sign_in.xml`
* `ic_fish.png`
* `anim_scale_and_flip.xml`
* `background_page_indicator.xml`

**XML Elements:** Use camel case for id's. The main reason is that the project is using [Kotlin Android Extensions](https://kotlinlang.org/docs/tutorials/android-plugin.html) So when you retrieve the instance of a UI element trough Kotlin Android Extensions within a view Kotlin class (Fragment/Activity/View) you will have variable named properly.