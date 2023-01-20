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
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |