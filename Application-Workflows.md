# Application Workflows

## Export workflow

[[[/data/ExportWorkflow.png|exportworkflow]]](https://github.com/geometalab/osmaxx/wiki/data/ExportWorkflow.png)

## Notification workflow

Note: Cross-system notification as envisioned in the diagram below might not be needed with celery running in the same codebase as Django. (Simply let the celery task execute all the follow-up stuff, too or let it queue new tasks that'll do that.)

![statusnotificationworkflow](https://cloud.githubusercontent.com/assets/97746/12554571/7b2a65ae-c37d-11e5-8086-d572c5ded0e5.png)


## Authentication workflow
[[[/data/AuthenticationWorkflow.png|authenticationworkflow]]](https://github.com/geometalab/osmaxx/wiki/data/AuthenticationWorkflow.png)
