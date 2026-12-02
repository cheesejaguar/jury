# jury
Santa Clara Superior Court Jury Duty Twitter Bot

Written for python 2.7, requires Beautiful Soup 4

Prior to first run:

```bash
pip install -r requirements.txt
```
then

```bash
python jury.py
```

Currently tweets out jury summons in the future, and also responds to @mentions. If you contact the bot with  mention, and have the message contents "Goup ###" it will respond by telling you when to report.

Supply local credentials in an untracked `key.json` with the string fields `consumer_key`, `consumer_secret`, `access_token`, and `access_token_secret`. Use your original provider configuration to create the JSON file.
