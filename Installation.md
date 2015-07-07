## Installation locally

### Get the code
* `git clone` this repository to a folder on your server

### Set up Twilio
To be able to make calls and send SMS you will need to sign up for an account at [Twilio](https://www.twilio.com). Once you have done this, you can visit the [Manage Numbers page](https://www.twilio.com/user/account/phone-numbers/incoming) to purchase a new number from which to make calls and send SMS.

If you visit your [Account Settings](https://www.twilio.com/user/account/settings) you will also be able to retrieve your *AccountSID* and *AuthToken* which you will need for the next steps.

   * Copy the file nhs_reminders/local_settings.py.sample to nhs_reminders/local_settings.py
   * Set the string value for ```TW_ACCOUNT_SID``` to the value from *AccountSID* above.
   * Set the string value for ```TW_AUTH_TOKEN``` to the value from *AuthToken* above.
   * Set the ```TW_FROM_NUMBER``` to the phone number that you purchased during Twilio setup.
   * Set the ```TW_ROOT_URL``` string value to the location of the /telephony/info url.

### Deploy Django app
* Set up and run Python virtualenv (virtualenv my-env; source my-env/bin/activate
* pip install -r requirements.txt
* Install redis (I downloaded v3.0.1 to Documents/redis-3.0.1) and start the server(./src/redis-server) 
** [I assume I should use the one from requirements.txt but can't find it on my machine???]
* Be in the virtual environment, and start celery (celery -A nhs_reminder worker -l info)
* python manage.py migrate
* python manage.py runserver localhost:8080 (or wherever)
* Load in browser and admire!

## Configuration



   