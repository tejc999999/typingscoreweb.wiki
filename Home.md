This application is an application which inputs typing score and displays ranking result.

If you register a score with the same user name, only the smallest score (highest score) will be reflected in the ranking.

On the screen displayed after entering the score, the ranking of the score at that time is displayed along with the number of past challenges, but this is the ranking compared with the highest score of other users.

If it is an IBM Cloud environment it will work immediately. In doing so, if you work with IBM Cloudant (if the environment variable VCAP_SERVICES exists), score and login users will be managed by IBM Cloudant.
Otherwise, it is managed by the built-in H2 database, but because it is not persisted, data will be lost if dropping the application.

Failure to log in 10 times will cause the account to be locked. Locked accounts need to be modified directly from DB, lock status and number of login failures.
The number of login attempts can be changed from parameter.properties.