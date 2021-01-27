## Before you begin
You need to supply Beam with your Klaviyo account’s **public API key**.

## Special Notes
Because Klaviyo doesn't have a way to send transactional batch emails, triggers with multiple recipients (_community progress_ and _community progress restart_) will trigger for each recipient individually.

# Getting Started

1. Create an Event name to track. There are 2 ways to do this:
   * Use the [Klaviyo Track API](https://www.klaviyo.com/docs#track)
     * `"token"` (string) is your Klaviyo public API key
     * `"event"` (string) is the name of the event you want to trigger, e.g. `"70 Percent Community Progress"`
     * `"customer_properties"` (hash/dictionary) is a dictionary with the key `"$email"` as a recipient email address (no email will send unless a Flow triggered by this event is already set up), e.g. `"{ "$email" : "hi@beamimpact.com" }"`
   * Call our endpoint POST `/email-trigger/test/` (this simply calls Klaviyo's Track API with your API key)
     * `"recipient"` (string-email) is the recipient's email address (no email will send unless a Flow triggered by this event is already set up), e.g. `"hi@beamimpact.com"`
     * `"template"` (string, defaults to `"Test"`) is the name of the event you want to trigger, e.g. `"70 Percent Community Progress"`