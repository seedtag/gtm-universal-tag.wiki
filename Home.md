# Seedtag Universal Tag for Google Tag Manager

Login to your Google Tag Manager account and follow the steps below:

1. On the left navigation pane, select 'Tags' then 'New'

1. Name the tag, and click the 'Tag Configuration' box

1. Select 'Discover more tag types in the Community Template Gallery'

1. Search for 'seedtag' in the top right search bar

1. Select 'Seedtag universal Tag' and click on 'Add to workspace'

1. Confirm adding the template to the workspace by selecting 'Add' after reading the permissions

1. Fill in the details provided by Seedtag (Advertiser ID and/or SID), then click 'Save'

    <img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-fields.png" width=800 />

    We can manage two types of event: **Visit** and **Lead**

    You could instantiate one Visit Tag and one Lead Tag.

1.  In order to track qualified visits we need a specific Trigger timer 

    You can create this timer Trigger by selecting 'Triggers' on the left navigation pane and then 'New'.

    Set a name, click the 'Trigger Configuration' box and choose 'Timer' trigger type.

    Set values as seen on following screenshot:

    <img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-timer.png" width=800 />

    Event name must be set to **seedtag.timer**.

    Interval value must be set to **30000** (30 seconds).

    A Page URL condition must be set to match any page (regex **.\***).

1. Create other triggers to manage your visit and lead pages ('Page View' trigger event type) and link them to Seedtag Universal tag instances

    In the following screenshot, the Visit Tag has two triggers (the 30s timer created in step above and an Page View trigger triggering on all pages).

    The Lead pages Page View trigger triggers only on some pages.

    <img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tags-summary.png" width=800 />

    At the end you need both triggers (Page View and Timer) atached to your tags.

1. You can now integrate gtm tags into your pages by clicking on gtm identifier to show snippet to copy paste

    <img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-snippet.png" width=800 />

1. Your configuration is ready to be published, you can click on Submit in top right and then on Publish

