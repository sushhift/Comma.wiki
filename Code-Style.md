Each time that you were in doubt about how to name a variable or something like that, check it out this section 😄

##Naming
**Resources:**  The project follow the convention of prefixing type:
* `activity_intro.xml`
* `fragment_sign_in.xml`
* `ic_fish.png`
* `anim_scale_and_flip.xml`
* `background_page_indicator.xml`

**XML Elements:** Use camel case for id's. The main reason is that the project is using [Kotlin Android Extensions](https://kotlinlang.org/docs/tutorials/android-plugin.html) So when you retrieve the instance of a UI element trough Kotlin Android Extensions within a view Kotlin class (Fragment/Activity/View) you will have variable named properly.

##Class file header
    /**
     * Licensed to the Apache Software Foundation (ASF) under one
     * or more contributor license agreements.  See the NOTICE file
     * distributed with this work for additional information
     * regarding copyright ownership.  The ASF licenses this file
     * to you under the Apache License, Version 2.0 (the
     * "License"); you may not use this file except in compliance
     * with the License.  You may obtain a copy of the License at
     *
     * http://www.apache.org/licenses/LICENSE-2.0
     *
     * Unless required by applicable law or agreed to in writing,
     * software distributed under the License is distributed on an
     * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
     * KIND, either express or implied.  See the License for the
     * specific language governing permissions and limitations
     * under the License.
     *
     * Created by Sushhi <3 on ${MONTH}/${YEAR}.
     */