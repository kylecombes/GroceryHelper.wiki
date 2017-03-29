# Introduction
Django handles creation of, maintenance of, saving to, and reading from the database. All we have to do is define models in `models.py` and Django does the rest.

# Setting up the Database
After you first clone the repo, you'll need to tell Django to set up the database. (It isn't included in the repo due to its size.) In Terminal in the project root, run

    ./setup_db.sh

Now your database (`db.sqlite3`) should be set up.

# Fetching a Store List
To download stores for a given range of ZIP codes, you need to run the following command in Terminal:

    python3 manage.py update_db --start-zip xxxxx --end-zip xxxxx --workers x

All of the stuff beginning with `--` are optional, but without using them the command will just make requests for all 99,449 ZIP codes in the US, using multithreading to make 50 requests at a time. The `--start-zip` option takes a ZIP code (as a number, not a string) to start at, and `--end-zip` tells the command which ZIP to stop at. `--workers` tells the command how many threads to use when making the requests, which essentially means it will make that many requests at a time. This helps to mitigate the effects of the delay experienced when waiting for each response.