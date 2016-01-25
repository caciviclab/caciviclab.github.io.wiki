1. Install the [back-end app](https://github.com/caciviclab/disclosure-backend/).
1. Run `python manage.py downloadnetfilerawdata` long enough to download `netfile_agencies.csv`
2. Find your agency "shortcut"
3. Run `python manage.py xformnetfilerawdata --agencies [AGENCY_SHORTCUT]` and verify that data are successfully populated.
4. Use the Django admin to edit ballot information.
5. Use a Django command to dump your ballot data (NYI; see https://github.com/caciviclab/disclosure-backend/issues/46)
6. Request that your agency be added to the nightly cron job on the publication server. Provide your ballot fixture data.

