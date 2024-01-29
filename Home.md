# Seedtag Universal Tag for Google Tag Manager

## Introduction
Google Tag Manager (GTM) allows you to implement Seedtag-universal Tag pixels easily. This article will guide you through adding and configuring the Seedtag tag in GTM in a few simple steps.

## Configure the Seedtag Tag in Google Tag Manager
To get started with tracking via Seedtag, you'll need to create the necessary tags in GTM. Seedtag - Universal Tag, supports both Visit and Lead tags.


### Add the Seedtag Universal Tag in GTM

Navigate to the Templates section in GTM.

<img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-template-gallery.png" width=800 />

In the Tag Templates section, click "Search Gallery" to find the Seedtag - Universal Tag.

<img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-search-template.png" width=800 />

Click "Add to workspace" to install the Seedtag template.

<img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-add-template.png" width=800 />

### Configure the Visit Pixel Tag

Create a new tag by navigating to the “Tags” section and clicking "New".

<img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-create-template.png" width=800 />

Select the Seedtag - Universal Tag for your tag configuration.

<img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-select-template.png" width=800 />

Enter your unique Advertiser ID.  Set the type to "Visit" for tracking visits across all pages.

<img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-set-adv.png" width=800 />

**Note**: Please check with your support representative for your **Advertiser ID**

Set up the trigger for the Visit tag by choosing 'All Pages' (Page View trigger) to ensure it fires on all page views.

<img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-visit-trigger.png" width=800 />

We need to setup an additional trigger to track Qualified visits. A qualified visit is when the user stays on the website for 30 seconds.

You can create this timer Trigger by selecting 'Triggers' on the left navigation pane and then 'New'.

Set a name, click the 'Trigger Configuration' box and choose 'Timer' trigger type.

Set values as seen on following screenshot:

<img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-timer.png" width=800 />

Event name must be set to **seedtag.timer**.

Interval value must be set to **30000** (30 seconds).

A Page URL condition must be set to match any page (regex **.\***).

You must add the two triggers on the visit tag to track both visits and quailified visits:

<img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-visit.png" width=800 />

### Configure the Lead Pixel Tag

Follow the same steps as for the Visit Pixel but set the tag type to "Lead".

<img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-lead.png" width=800 />

Define a specific trigger that corresponds to the advertiser's definition of a lead event, such as a form submission. If you don’t already have a trigger for the lead event, Create a new trigger for the Lead event.

<img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-lead-trigger.png" width=800 />

Choose from the available options that match your needs for the Lead event trigger.

<img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-lead-trigger-choose.png" width=800 />

Assign the created trigger to your Lead tag.

<img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-lead-trigger-assign.png" width=800 />

No need to to create a new Time trigger instance, you can assign the one created in Visit steps to your Lead Tag.

Save the Lead tag.

<img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-lead-trigger-save.png" width=800 />

### Deploy configured tags

You can now integrate your tags into your pages by clicking on gtm identifier to show snippet to copy paste

<img src="https://github.com/seedtag/gtm-universal-tag/wiki/images/gtm-tag-snippet.png" width=800 />

Your configuration is ready to be published, you can click on Submit in top right and then on Publish.

## Support and Troubleshooting
For support and troubleshooting, reach out to the Seedtag support team for assistance.
performance@seedtag.com