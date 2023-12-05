# Seedtag Universal Tag for Google Tag Manager

Login to your Google Tag Manager account and follow the steps below:

1. On the left navigation pane, select 'Tags' then 'New'

1. Name the tag, and click the 'Tag Configuration' box

1. Select 'Discover more tag types in the Community Template Gallery'

1. Search for 'seedtag' in the top right search bar

1. Select 'Seedtag universal Tag' and click on 'Add to workspace'

1. Confirm adding the template to the workspace by selecting 'Add' after reading the permissions

1. Fill in the details provided by Seedtag, then click 'Save'

    <img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-fields.png" width=800 />

    We can manage two types of event: **Visit** and **Lead**

    You could instantiate one Visit Tag and one Lead Tag.

1.  In order to track qualified visits we need a specific Trigger timer named **seedtag.timer**

    You can create this timer Trigger by selecting 'Triggers' on the left navigation pane and then 'New'.

    Set a name, click the 'Trigger Configuration' box and choose 'Timer' trigger type.

    Set values as seen on following screenshot:

    <img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-timer.png" width=800 />

1. Create other triggers to manage your visit and lead pages ('Page View' trigger event type) and link them to Seedtag Universal tag instances

    In the following screenshot, the Visit Tag has two triggers (the 30s timer created in step above and an Page View trigger triggering on all pages).

    The Lead pages Page View trigger triggers only on some pages.

    <img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tags-summary.png" width=800 />

    At the end you need both triggers (Page View and Timer) atached to your tags.

1. You can now integrate gtm tags into your pages by clicking on gtm identifier to show snippet to copy paste

    <img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-snippet.png" width=800 />

1. Your configuration is ready to be published, you can click on Submit in top right and then on Publish

1. If you want to debug your actual configuration, you can click on Preview

    Then you need to specify one page url where you put gtm snippet

    <img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-debug.png" width=800 />

    Then click Connect

    You must see a small window indicating that assistant is connected:

    <img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-assistant-connected.png" width=800 />

    On the debugger page, you can now see if integration is ok and list all gtm events

    <img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-debugger.png" width=800 />