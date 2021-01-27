## Before you begin
You need to supply Beam with your Klaviyo account’s **public API key**.

## Special Notes
Each email trigger can use a different event name/email flow or share one, it is completely customizable.

Because Klaviyo doesn't have a way to send transactional batch emails, triggers with multiple recipients ([_community progress_](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Triggers-with-Klaviyo#community-progress) and [_community progress restart_](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Triggers-with-Klaviyo#community-progress-restart)) will trigger for each recipient individually.

# Getting Started

1. Create an Event name to track. There are 2 ways to do this:
   * Call our endpoint POST `/email-trigger/test/`
      * `"recipient"` (string-email) is the recipient's email address (no email will send unless a Flow triggered by this event is already set up), e.g. `"hi@beamimpact.com"`
      * `"template"` (string, defaults to `"Test"`) is the name of the event you want to trigger, e.g. `"70 Percent Community Progress"`
   * Use the [Klaviyo Track API](https://www.klaviyo.com/docs#track) (Our endpoint uses the Klaviyo Track API)
      * `"token"` (string) is your Klaviyo public API key
      * `"event"` (string) is the name of the event you want to trigger, e.g. `"70 Percent Community Progress"`
      * `"customer_properties"` (hash/dictionary) is a dictionary with the key `"$email"` as a recipient email address (no email will send unless a Flow triggered by this event is already set up), e.g. `"{"$email": "hi@beamimpact.com"}"`
2. Create the flow.
   1. The process is [documented by Klaviyo here](https://help.klaviyo.com/hc/en-us/articles/360003165732-Guide-to-Using-Flows-to-Send-Transactional-Emails#how-to-create-a-transactional-email3), and outlined:
      1. Create the flow triggered by your new metric Event name.
      2. Contact Klaviyo's Customer Success Team to verify the email is transactional
   2. You can test your flow by calling our endpoint POST `/email-trigger/test/` like in Step 1.
      * You can use dynamic email data, [documented by Klaviyo here](https://help.klaviyo.com/hc/en-us/articles/115002779071-Personalize-Flow-Emails-with-Dynamic-Event-Data)
      * When calling our endpoint, include `"global_properties"` (dict) as a dictionary of test data, e.g. `"{"data_name": "data_value"}"`
3. Create the Beam email trigger. Call our endpoint PUT `/email-trigger/`
   * `"type"` (string) is the email trigger type: [`"community_progress"`](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Triggers-with-Klaviyo#community-progress), [`"community_progress_restart"`](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Triggers-with-Klaviyo#community-progress-restart), [`"user_progress"`](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Triggers-with-Klaviyo#user-progress), or [`"user_progress_restart"`](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Triggers-with-Klaviyo#user-progress-restart)
   * `"template"` (string, max length 100) is the name of your event
   * `"percent"` (float, min value 0.0, max value 1.0) is the decimal percentage progress needed to trigger this event, required for types [_community progress_](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Triggers-with-Klaviyo#community-progress) and [_user progress_](https://github.com/vivekah/beam_sdk_documentation/wiki/Email-Triggers-with-Klaviyo#user-progress), ignored for the rest

Step 2.i must be done by you, but we can help with anything else which involves our endpoints. Just let us know and we can coordinate with you.

# Email Trigger Types

## Community Progress

Triggers when the percent of the community's progress bar is passed

Recipient: each of the users who contributed toward the current community goal of the nonprofit

You can have one version for each percent

### Dynamic Event Data included
* `"nonprofit"` (string) - The name of this nonprofit
* `"cause"` (string) - The name of this nonprofit's cause
* `"community_goal"` (string) - The goal description of this nonprofit's community goal
* `"community_goal_image"` (string-URL) - The URL of the image for this nonprofit's community goal
* `"times_completed"` (int) - The number of times the community has completed this nonprofit's community goal
* `"has_completed"` (boolean) - Whether the community has ever completed this nonprofit's community goal
* `"community_progress"` (int between 0 and 100) - the percent progress the community has made toward the current community goal of this nonprofit, **could be larger than the trigger percent** (e.g. if one large transaction pushed the progress from 69% past the 70% trigger to 71%, this would be `71`)
* `"community_progress_image"` (string-URL) - The URL of the image of a progress bar corresponding to `"community_progress"`

## Community Progress Restart

Triggers when the nonprofit's community goal is surpassed

Recipient: each of the users who contributed toward the recently surpassed community goal of the nonprofit

You can have one version

### Dynamic Event Data included
* `"nonprofit"` (string) - The name of this nonprofit
* `"cause"` (string) - The name of this nonprofit's cause
* `"community_goal"` (string) - The goal description of this nonprofit's community goal
* `"community_goal_image"` (string-URL) - The URL of the image for this nonprofit's community goal
* `"times_completed"` (int) - The number of times the community has completed this nonprofit's community goal
* `"first_time_completed"` (boolean) - Whether this is the first time the community has ever completed this nonprofit's community goal
* `"community_progress_image"` (string-URL) - The URL of the image of a progress bar that's complete

## User Progress

Triggers when the percent of the user's progress bar is passed

Recipient: the user who made progress

You can have one version for each percent

### Dynamic Event Data included
* `"nonprofit"` (string) - The name of this nonprofit
* `"cause"` (string) - The name of this nonprofit's cause
* `"user_goal"` (string) - The goal description of this nonprofit's individual goal
* `"user_goal_image"` (string-URL) - The URL of the image for this nonprofit's individual goal
* `"times_completed"` (int) - The number of times the user has completed this nonprofit's individual goal
* `"has_completed"` (boolean) - Whether the user has ever completed this nonprofit's individual goal
* `"user_progress"` (int between 0 and 100) - the percent progress this user has made toward the current individual goal of this nonprofit, **could be larger than the trigger percent** (e.g. if one large transaction pushed the progress from 69% past the 70% trigger to 71%, this would be `71`)
* `"user_progress_image"` (string-URL) - The URL of the image of a progress bar corresponding to `"user_progress"`

## User Progress Restart

Triggers when the nonprofit's individual goal is surpassed

Recipient: the user who surpassed their goal

You can have one version

### Dynamic Event Data included
* `"nonprofit"` (string) - The name of this nonprofit
* `"cause"` (string) - The name of this nonprofit's cause
* `"user_goal"` (string) - The goal description of this nonprofit's individual goal
* `"user_goal_image"` (string-URL) - The URL of the image for this nonprofit's individual goal
* `"times_completed"` (int) - The number of times the user has completed this nonprofit's individual goal
* `"first_time_completed"` (boolean) - Whether this is the first time the user has ever completed this nonprofit's individual goal
* `"user_progress_image"` (string-URL) - The URL of the image of a progress bar that's complete
