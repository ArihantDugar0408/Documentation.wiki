# Alarms

[Visit here](https://byjus.app.coralogix.in/#/alerts)

### 1. Notification Service

|Sl No   |Name   |Description   |Severity   |Conditions   |Frequency   |Email   |Weebhook |
|---|---|---|---|---|---|---|---|
|1   |notification-service-airtel-sms-callback-delay   |Delivery Time for success callback has crossed the threshold for 20% of last 10secs   |Warning   |More than 25 for 20% of last 10 min   |10 min  |Sonia.Behl@airtel.com|Zenduty, Slack|
|2  |notification-service-value-first-callback-delay   |ValueFirst Delivery Time for success callback has crossed the threshold for 20% of last 10secs   |Warning   |More than 25 for 20% of last 10 min   |10 min   |   |Zenduty, Slack |
|3   |notification-service-gupshup-callback-delay   |Gupshup Delivery Time for success callback has crossed the threshold for 20% of last 10secs   |Warning   |More than 25 for 20% of last 10 min   |10 min   |   |Zenduty, Slack |
|4   |notification-service-otp-api-exception   |   |Error   |More than 0 for 10% of last 10 mins   |10 min   |   |Zenduty,Slack,Jira |
|5   |notification-service-circuit-state   |   |Warning   |More than 0 for 90% of last 10 mins   |10 min   |   |Zenduty, Slack |
|6   |notification-service-vendor-failure   |Error count from vendor has crossed the threshold   |Warning   |More than 1 for 10% of last 10 mins   |10 mins   |   |Zenduty, Slack |
|7   |notification-service-5xx-error|   |Error   |More than 0 for 20% of last 10 min   |10 mins   |   |Zenduty, Slack   |
|8   |notification-service-email-latency|   |Warning   |More than 3000 for 20% of last 10 mins   |10 mins   |   |Zenduty, Slack   |
|9 |notification-service-email-latency-high-priority| |Warning |More than 3000 for 20% of last 10 mins |10 mins | |Zenduty,Slack,Jira |
|10 |notification-service-resilience-circuit | |Warning |More than 0 for 20% of last 10 mins |10 mins | |Zenduty,Slack |
|11 |notification-service-no-vendor-failure |No Vendor assigned to request  |Warning |More than 5 for 20% of last 10 mins |10 mins | |Zenduty, Slack |
|12 |notification-service-failure-callback-value-first |Too many failure statuses received from callbacks from value-first |Warning |More than 50 for 10% of last 10 mins |10 mins | |Zenduty,Slack |
|13 |notification-service-failure-callback-airtel |Too many failure statuses received from callbacks from airtel |Warning |More than 50 for 10% of last 10 mins |10 mins | |Zenduty, Slack |
|14 |notification-service-failure-callback-gupshup |Too many failure statuses received from callbacks from gupshup |Warning |More than 50 for 10% of last 10 mins |10 mins | |Zenduty, Slack |
|15 |notification-service-latency | |Warning |More than 3000 for 20% of last 10 mins  |10 mins | |Zenduty,Slack |
|16 |notification-service-callback-count |check if the connection with either Airtel or Gupshup or ValueFirst is down if callbacks received are 0 for >5 mins out of the last 10 mins |Warning |Less than 1 for 50% of last 10 mins |10 mins | |Zenduty, Slack |
|17 |notification-service-vendor-latency| |Warning |More than 3000 for 20% of last 10 mins |10 mins | |Zenduty, Slack| 
|18 |notification-service-4xx-error |4xx errors were noticed in the Notification Service |Error |More than 100 for 10% of last 10 mins |10 mins | |Zenduty,Slack,Jira |
|19 |notification-service-high-CPU-utilisation | |Critical |More than 60 for 20% of last 10 mins |10 mins| |Zenduty,Slack,Report_to_coralogix |
|20 |notification-service-latency-high-priority | |Warning |More than 5000 for 20% of last 10 mins |10 mins | |Zenduty,Slack,Jira |
|21 |notification-service-otp-count |Check whether the service is down because the number of sms received is 0 for 2 mins out of the last 10 min |Warning |Less than 1 for 20% of last 10 mins |10 mins | |Zenduty,Slack |
|22 |notification-service-vendor-latency-high-priority | |Warning |More than 5000 for 20% of last 10 mins |10 mins | |Zenduty,Slack,Jira|
|23 |notification-service-logs-missing |Logs are missing for notification service in coralogix |Warning |Less than 1 for 10 mins |10 mins | | Zenduty,Slack|


