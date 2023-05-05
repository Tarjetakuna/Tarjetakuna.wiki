## Annie
During this sprint I worked on finshing the ui and refactors to make the code more maintainable. In general it took a lot longer than I thought mainly due to random things not working and having to rewrite a lot of the layouts, as some pr's coming through and having to constantly fix merge conflicts. Then, I started working on the user home page where once the user is logged in, they have a personalized home screen with their name and statistics and planning to have a "card of the day" displayed. I didn't get too far with that as I had a lot of my days in the second week blocked out due to my bachelor project experiments, and I had quite a few problems with the tests, so I will need to finish that next sprint. 
## Julien

During this sprint, my first task was to finish the scanner fragment to get the live video feed of the camera on the application. It works locally, but all tests on cirrus CI always fail, so that we didnt merge it into the main branch until now.
My second task was to do the text detection in the image. This was delayed a lot as it depends on the first task. However the implementation works as well locally, and text can be detected in images.

## Bastien
During this sprint, I implemented a view to display the cards returned by the API. The task was not very complicated but the fact that the API used was changed during the sprint slowed down my work a bit. However, I had a lot of other things to do during this sprint, so I started to do it at the last moment. I didn't have time to finish my task in time to merge it. 
I realize that I did not plan my work very well these last two weeks. I will try to do better for the next sprint.

## William
During this sprint, I finished implementing the cache (local database) and I synced it with firebase when possible. I encounted a lot difficulties during the tests which has extended the hours I spent on this issue. Because of it, I did not manage to finish my second task which was to implement another cache for the web API cards. Furthermore, since Bastien was migrating the web API into the browser, it made my work "useless" and I probably have to redo it later on. I also encountered a problem with the version of the database and I had to add a "migrating function" which I am currently working on.
Overall, the first task was done smoothly (except for the tests) and the second one was a bit harder to implement.
## Kelvin
During this sprint, I started my first task which was to make some tests more consistent by adding a mockData so that we don't have to constantly create new MagicCards/sets.

Then I turned to my second task, which was to solve the problem of certificates at the level of images taken from the Gatherer API. I realized that a new API called Scryfall exists and is vastly better. So I proceeded to the complete change of the API. Now queries are very fast, there is extra data which is gigantic, and finally images can finally be downloaded and shown to the user!

For my last task, it is not finished yet, so I have the branch which is still in progress. It is a question of improving the SingleSet and eventually the SingleCard as well. I took quite an inordinate amount of time to display an SVG file, but now it's done!
## Team summary
In general, this sprint was a lot of work for all of us and the tests have caused us a lot of problems on how to implement them and how to make it pass Cirrus CI. Especially the Cirrus CI tests were hard to resolve since all of our tests worked locally.

To sum up, we still have made major improvement on the application with the new design, database, scanner and card display errors