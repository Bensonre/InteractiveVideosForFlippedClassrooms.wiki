# Code Review Request that was addressed

## Update readme for Mac Users
One of the most common request we received was to update our Read me to include instructions for how to run the system on Mac. Unfortunately, none of us are developing from a Mac Machine so we had not thought of this being an issue. Also, none of us are proficient enough in docker enough to set up containers to run an apache server quickly and with only a week left and other bugs to fix our solution was to run a Virtual Machine of a Mac and see if we could get it working with the same Softwares we used on Windows. This proved to be possible with the only major difference being lack of good online tutorials to reference in our documentation and different file paths. fortunately, I noticed no bugs we were not already aware of developing on the Mac Systems.

## Provide better UI for path to direct users
One reviewer requested that we provide a clear path for our users to go through when creating a Package as an Instructor. This, unfortunately, would go against our goals of decoupling the process so It could be done in any order. Our Product is simply a code spike that Concept where hose plans to implement into their system. We left no clear path so that it could be implemented into concept warehouse in any order they choose with as little decoupling as possible. Instead, to address this we added a Test case for the users to follow on we read me.

## More comments
A few of our reviewers said that we had a lack of comments, others claimed we had ample. We went with the harsher criticism and added comments describing almost all of our functions and added some more comments to areas that might be deemed complex.

