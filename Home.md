# Database

### Fetching a Store List
To download stores for a given range of ZIP codes, you need to run the following command in Terminal:

    python3 update_db --start-zip xxxxx --end-zip xxxxx --workers x

All of the stuff beginning with `--` are optional, but without using them the command will just make requests for all 99,449 ZIP codes in the US, using multithreading to make 50 requests at a time. The `--start-zip` option takes a ZIP code (as a number, not a string) to start at, and `--end-zip` tells the command which ZIP to stop at. `--workers` tells the command how many threads to use when making the requests, which essentially means it will make that many requests at a time. This helps to mitigate the effects of the delay experienced when waiting for each response.

As a concrete example, to get stores in the ZIP codes around Needham, run the following:

    python3 update_db --start-zip 2000 --end-zip 3000 -workers 100

A new SQLite database file called `grocery_db.sqlite` should now exist in the root of the project.

If something ever happens to your database and you want to start over, all you need to do is delete the `grocery_db.sqlite` and rerun the above command. If you want to backup your database, just make a copy of the `grocery_db.sqlite` file.

### Accessing Store Data
To access store data, you'll need to use the `StoreInfoAccessor` class in `database.py`. The methods that do not begin with an underscore are made for you to use. (Just ignore the methods beginning with underscores -- they're for internal use.)