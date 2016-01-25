# Application Workflows

## Export workflow

![exportworkflow](https://cloud.githubusercontent.com/assets/97746/12554480/0827e180-c37d-11e5-907c-e3ada62d51bf.png)


## Notification workflow

Note: Cross-system notification as envisioned in the diagram below might not be needed with celery running in the same codebase as Django. (Simply let the celery task execute all the follow-up stuff, too or let it queue new tasks that'll do that.)

![statusnotificationworkflow](https://cloud.githubusercontent.com/assets/97746/12554571/7b2a65ae-c37d-11e5-8086-d572c5ded0e5.png)


## Authentication workflow

![authenticationworkflow](https://cloud.githubusercontent.com/assets/97746/12554507/345a260a-c37d-11e5-9dc0-401d6c6083a4.png)
