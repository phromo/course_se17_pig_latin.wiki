## 2017-01-16, Martin
I'm familiar with CI tools and technology stacks in C#, python, ruby, java, etc. For this project I wanted to take the opportunity to further familiarize myself with the language that will eventually rule the world: javascript (whether you like it or not).

In a world of ecosystems, being able to utilize community work is key. Therefore, I started out using a "full" project templating system called vue-cli (built for use with the Vue UI framework). Using this scaffold command asks me for project name and license, and then creates a skeleton structure with everything configured, including package management, build tools, unit and end-to-end testing.

On top of this I added a CircleCI as the CI-as-a-service offering since it seemed less bloated compared to Travis. Fiddling around a bit with the Hello world sample I generated the skeleton with a library file `pigspeak.js` for defining business logic, `Hello.vue` for the main UI, and `pigspeak.spec.js` for the rspec-style unit tests.

All set for further work!