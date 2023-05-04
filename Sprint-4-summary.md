## Annie
## Julien

During this sprint, my first task was to finish the scanner fragment to get the live video feed of the camera on the application. It works locally, but all tests on cirrus CI always fail, so that we didnt merge it into the main branch until now.
My second task was to do the text detection in the image. This was delayed a lot as it depends on the first task. However the implementation works as well locally, and text can be detected in images.

## Bastien
## William
## Kelvin
During this sprint, I started my first task which was to make some tests more consistent by adding a mockData so that we don't have to constantly create new MagicCards/sets.

Then I turned to my second task, which was to solve the problem of certificates at the level of images taken from the Gatherer API. I realized that a new API called Scryfall exists and is vastly better. So I proceeded to the complete change of the API. Now queries are very fast, there is extra data which is gigantic, and finally images can finally be downloaded and shown to the user!

For my last task, it is not finished yet, so I have the branch which is still in progress. It is a question of improving the SingleSet and eventually the SingleCard as well. I took quite an inordinate amount of time to display an SVG file, but now it's done!
## Team summary