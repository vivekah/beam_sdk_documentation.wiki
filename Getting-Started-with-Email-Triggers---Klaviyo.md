## Before you begin
You need to supply Beam with your Klaviyo account’s **public API key**.

## Special Notes
Each email trigger can use a different event name/email flow or share one, it is completely customizable.

Because Klaviyo doesn't have a way to send transactional batch emails, triggers with multiple recipients ([_community progress_](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Trigger-Types#community-progress) and [_community progress restart_](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Trigger-Types#community-progress-restart)) will trigger for each recipient individually.

# Getting Started

1. Create an Event name to track. There are 2 ways to do this:
   * Call our endpoint [POST `/email-trigger/test/`](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Trigger-Endpoints#post-email-triggertest)
      * `"recipient"` (string-email) is the recipient's email address (no email will send unless a Flow triggered by this event is already set up), e.g. `"hi@beamimpact.com"`
      * `"template"` (string, defaults to `"Test"`) is the name of the event you want to trigger, e.g. `"70 Percent Community Progress"`
   * Use the [Klaviyo Track API](https://www.klaviyo.com/docs#track) (Our endpoint uses the Klaviyo Track API)
      * `"token"` (string) is your Klaviyo public API key
      * `"event"` (string) is the name of the event you want to trigger, e.g. `"70 Percent Community Progress"`
      * `"customer_properties"` (hash/dictionary) is a dictionary with the key `"$email"` as a recipient email address (no email will send unless a Flow triggered by this event is already set up), e.g. `"{"$email": "hi@beamimpact.com"}"`
2. Create the flow.
   1. The process is [documented by Klaviyo here](https://help.klaviyo.com/hc/en-us/articles/360003165732-Guide-to-Using-Flows-to-Send-Transactional-Emails#how-to-create-a-transactional-email3), and outlined:
      1. Create the flow triggered by your new metric Event name.
         * You can use dynamic event data, [documented by Klaviyo here](https://help.klaviyo.com/hc/en-us/articles/115002779071-Personalize-Flow-Emails-with-Dynamic-Event-Data)
      2. Contact Klaviyo's Customer Success Team to verify the email is transactional
   2. You can test your flow by calling our endpoint [POST `/email-trigger/test/`](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Trigger-Endpoints#post-email-triggertest) like in Step 1.
      * Optionally, to test dynamic event data, include `"global_properties"` (dict) as a dictionary of test data, e.g. `"{"data_name": "data_value"}"`
3. Create the Beam email trigger. Call our endpoint [PUT `/email-trigger/`](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Trigger-Endpoints#put-email-trigger)
   * `"type"` (string) is the email trigger type: [`"community_progress"`](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Trigger-Types#community-progress), [`"community_progress_restart"`](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Trigger-Types#community-progress-restart), [`"user_progress"`](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Trigger-Types#user-progress), or [`"user_progress_restart"`](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Trigger-Types#user-progress-restart)
   * `"template"` (string, max length 100) is the name of your event
   * `"percent"` (float, min value 0.0, max value 1.0) is the decimal percentage progress needed to trigger this event, required for types [_community progress_](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Trigger-Types#community-progress) and [_user progress_](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Trigger-Types#user-progress), ignored for the rest

Step 2.i must be done by you, but we can help with anything else which involves our endpoints. Just let us know and we can coordinate with you.