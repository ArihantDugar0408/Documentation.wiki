# UI field details for tracking Notification Request

[Visit here](https://coreplatform-stage.byjus.onl/searchNotificationStatus)

|Sl No   |Field   |Explanation   |Example   |
|---|---|---|---|
|1   |Channel   |Notification channel which needs to be tracked such as Email , SMS, IVR and WhatsApp   |SMS   |
|2   |Request Type   |Field which the user wants to use in order to track the request , such as traceId, trackingId, PhoneNumber and Email   |traceId   |
|3   |Receiver  |This field appears if Request Type selected is either phone number or email ,in which user needs to enter, either mobile number or Email based on Request Type  |8240603403 (Phone number should be without country code)  |
|4   |traceId   |This field appears if Request Type selected is traceId, in which user needs to enter the traceId of the request, received in the response payload of the request |trace-id-11-2023-01-20T10:46:07.704-905554   |
|5   |trackingId   |This field appears if Request Type selected is trackingId, in which user needs to enter the trackingId of the request , added in request payload   |abc123   |
|6   |Service   |Service on which user wants to search his request, can be promotional/transactional or OTP  |OTP   |
|7   |Environment   |Environment on which user wants to search his request, can be production or staging   |staging   |
|8   |Start date   |Start date and time from which the request needs to be tracked   |02/01/2023,04:34:12PM  |
|9   |End date   |End date and time from which the request needs to be tracked (Should be greater than start date   |03/01/2023,04:34:12PM  |