## API for tracking Notification Request
### 1. Overview: 
The logs of the system are being emitted into coralogix.The purpose of the API is to fetch the required information such as,
1. Errors while processing the request.
2. Attempts made through service providers.
3. Response received from service providers.
4. callbacks received from service providers.
from the logs and give it to the user. The API uses ELastiSearch API to querry into the coralogix index. All the necessary information is then mapped from the coralogix index to the POJO object of the models created, hence making it easy to access all the required fields from their corresponding getters and setters.
Sample Curl:

```bash
curl --location --request POST 'https://h-stage-apigateway.byjus.onl/notification-service/api/v1/search-notification-status' \
--header 'Content-Type: application/json' \
--data-raw '{
    "traceId":"trace-id-11-2023-01-12T07:47:02.953-201294",
    "channel":"sms",
    "serviceName":"h",
    "environment":"prod",
    "receiver":"",
    "trackingId":"",
    "startDate":"2023-01-02T09:38:42.000",
    "endDate":"2023-01-02T010:38:42.000"
}'
```
### 2. Querries used: 
The query used is MatchPhraseQuerry, which matches the phrase present in a text. For example,if a `log.message` contains, `"Gupshup: SMS status for 1212232333 success (null)"`, the if apply MatchPhraseQuerry with the field as `log.message` and value as `"SMS status for"` and we get the all the logs of given index containing this value as a phrase in the given field.
In addition to this query, we are also using `minimumShouldMatch`, which sets the threshold as how many queries should match if we want that document(log).
Similarly, we use message phrase from callback and attempt logs to get those documents.

## UI field details for tracking Notification Request

[Visit here](https://coreplatform-stage.byjus.onl/searchNotificationStatus)

|Sl No   |Field   |Explanation   |Example   |
|---|---|---|---|
|1   |Channel   |Notification channel which needs to be tracked such as Email, SMS, IVR, and WhatsApp   |SMS   |
|2   |Request Type   |Field which the user wants to use in order to track the request, such as traceId, trackingId, PhoneNumber and Email   |traceId   |
|3   |Receiver  |This field appears if Request Type selected is either phone number or email ,in which user needs to enter, either mobile number or Email based on Request Type  |8240603403 (Phone number should be without country code)  |
|4   |traceId   |This field appears if Request Type selected is traceId, in which user needs to enter the traceId of the request, received in the response payload of the request |trace-id-11-2023-01-20T10:46:07.704-905554   |
|5   |trackingId   |This field appears if Request Type selected is trackingId, in which user needs to enter the trackingId of the request , added in request payload   |abc123   |
|6   |Service   |Service on which user wants to search his request, can be promotional/transactional or OTP  |OTP   |
|7   |Environment   |Environment on which user wants to search his request, can be production or staging   |staging   |
|8   |Start date   |Start date and time from which the request needs to be tracked   |02/01/2023,04:34:12PM  |
|9   |End date   |End date and time from which the request needs to be tracked (Should be greater than start date   |03/01/2023,04:34:12PM  |


<img width="1578" alt="image" src="https://user-images.githubusercontent.com/114744434/222341144-03bdf58c-ce59-432c-bcb6-0050a93c3e13.png">
