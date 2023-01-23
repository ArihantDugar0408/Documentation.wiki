## Vernacular Support provided by service providers
### 1. Airtel: 
If the text being sent to airtel is in any format other than English, then the text needs to be encoded to NCR(Decimal) before sending.

Code:

    for (char each: input.toCharArray()) {
      output.append(String.format("&#%04d;", (int) each));
    }
### 2. Gupshup: 
If the text being sent to Gupshup is in any format other than English, then in the query params we should add `msg_type` as `Unicode_Text`

## **Note: The locale field in the request body must be set according to the text being passed or the template being used. For example, if the text is English then the locale should be set to `en`.