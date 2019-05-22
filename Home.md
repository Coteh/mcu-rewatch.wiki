Welcome to the mcu-rewatch wiki!

# Adding a movie

To add a future MCU film to the web app, perform the following steps:

1. Change the `NUMBER_OF_MCU_MOVIES` constant value in `site/lib/constants`
    - For a new MCU movie, increment the value by one and that new MCU movie will have that incremented value as its "ID"
1. Add an entry in `build/movie_posters.json` linking the new movie ID to a link to the poster image on IMDb
1. In `site/assets/data/orderings.json`, add a new entry to each respective ordering
    - Currently, you must use the *index* of the movie rather than its ID, but [an issue has been created to have orderings use ID instead](https://github.com/Coteh/mcu-rewatch/issues/5)

Once the movie is successfully added, submit a PR to have it added into the main branch. Also feel free to suggest any corrections to the wiki that should be made.