You will need to prepare some users and group to practice for different purpose.  Although it is possible to just use a user for practice. 
For best practice, all user shall attached to the group and the rule will be assigned to the group level.

| Group               | User              | Access / Policy           |        Remark                       |
|---------------------|-------------------|---------------------------|-------------------------------------|
| admin               |                   |                           | Administrator Group of users        |
|                     | das-admin         | AWS web console           | To login to AWS web console         |
|                     |                   | programmatic access       |                                     |
| das-cloud9-group    |                   |                           |                                     |
|                     | das-cloud9-user   | AWS web console           | developer cloud9 account            |
|                     |                   | programmatic access       |                                     |
| das-github-group    |                   |                           |                                     |
|                     | das-github-user   | AWS web console           | DevOps account                      |
|                     |                   | programmatic access       |                                     |