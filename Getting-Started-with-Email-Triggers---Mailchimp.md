## Before you begin
You need a Mailchimp account with a **Transactional Email plan** since our integration triggers transactional emails. [Here are the steps](https://mailchimp.com/help/add-or-remove-transactional-email/#Add_Transactional_Email) to adding transactional email to your Mailchimp account.

You need to supply Beam with an **API key** from your Mailchimp account.

## Special Notes
Each email trigger can use a different template or share one, it is completely customizable.

# Getting Started

1. Create the template.
   1. The process is [documented by Mailchimp here](https://mailchimp.com/developer/transactional/docs/templates-dynamic-content/#creating-templates)
      * You can use dynamic content, [documented by Mailchimp here](https://mailchimp.com/developer/transactional/docs/templates-dynamic-content/#dynamic-content)
   2. You can test your template by calling our endpoint [POST `/email-trigger/test/`](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Trigger-Endpoints#post-email-triggertest)
      * `"recipient"` (string-email) is the email address of your test recipient
      * `"template"` (string, max length 100) is your template ID
      * optionally to test dynamic content, include `"global_properties"` (dict) as a dictionary of test data, e.g. `"{"data_name": "data_value"}"`
2. Create the Beam email trigger. Call our endpoint [PUT `/email-trigger/`](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Trigger-Endpoints#put-email-trigger)
   * `"type"` (string) is the email trigger type: [`"community_progress"`](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Trigger-Types#community-progress), [`"community_progress_restart"`](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Trigger-Types#community-progress-restart), [`"user_progress"`](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Trigger-Types#user-progress), or [`"user_progress_restart"`](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Trigger-Types#user-progress-restart)
   * `"template"` (string, max length 100) is your template ID
   * `"percent"` (float, min value 0.0, max value 1.0) is the decimal percentage progress needed to trigger this event, required for types [_community progress_](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Trigger-Types#community-progress) and [_user progress_](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Trigger-Types#user-progress), ignored for the rest

Step 1.i must be done by you, but we can help with anything else which involves our endpoints. Just let us know and we can coordinate with you.