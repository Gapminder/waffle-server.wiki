Make a private Github repo
Add Github account `gapminderdeploy` to the list of collaborators of your private repo
Add your private Github repo in WS CLI
When importing dataset choose "Private" in WS CLI
Chose `Generate Access Token` in WS CLI, then chose the repo that was imported in the previous steps
Copy the generated access token to clipboard
```
-------------------------------------------------------------------------
Generated Access Token :: 8245ddddd000011110000000000aaaaaa0000bbbbbccccc7
-------------------------------------------------------------------------
```

When doing dataset configuration in vizabi, add a property `dataset_access_token`, for example:
```
VIZABI_MODEL.data = {
  "reader": 'waffle',
  "path": 'https://waffle-server-dev.gapminderdev.org/api/ddf/ql',
  "dataset": 'Gapminder/ddf--my--private--dataset#branch',
  "assetsPath": 'https://import-waffle-server-dev.gapminderdev.org/api/ddf/assets/',
  "dataset_access_token": "8245ddddd000011110000000000aaaaaa0000bbbbbccccc7"
};
```