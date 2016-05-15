#Documentation

This software is used as a teacher-student conversation tool during "laboratory" courses. Teachers can easily review student's weekly work and give points and feedback, which students can easily view from the course page.

##Usage

The project is currently very WIP, and many of the big features are missing. 

##Testing

The project is tested with RSpec and capybara. Most of the tests are integration tests simulating the usage of the software, and some small things in models are also unit tested. Test coverage target is 100%, but it currently sits on 98% because some error messages are not tested, because they should not be easily reached (there are HTML5-checks clientside for correct input, and user should not be able to give invalid input unless he/she's using an outdated browser or trying to break the system)

##Database schema

![Database schema](https://raw.githubusercontent.com/TheDuckFIN/labtool-enhanced/master/doc/database.png)