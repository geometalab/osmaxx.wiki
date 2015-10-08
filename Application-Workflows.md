# Application Workflows

## Export workflow

![](https://raw.githubusercontent.com/geometalab/osmaxx-wiki-vault/master/ExportWorkflow.png)


## Notification workflow

Note: Cross-system notification as envisioned in the diagram below might not be needed with celery running in the same codebase as Django. (Simply let the celery task execute all the follow-up stuff, too or let it queue new tasks that'll do that.)

![](https://raw.githubusercontent.com/geometalab/osmaxx-wiki-vault/4edf6ca12e246111118f900144ffdcddad9c2b60/StatusNotificationWorkflow.png)


## Authentication workflow

![](https://raw.githubusercontent.com/geometalab/osmaxx-wiki-vault/master/AuthenticationWorkflow.png)