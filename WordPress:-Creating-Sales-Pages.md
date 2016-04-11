## What's in This Document

  * [Step 1: Create a New Sales Page](#step-1-create-a-new-sales-page)
  * [Step 2: Configure the Sales Page](#step-2-configure-the-sales-page)
    * [Page Settings](#page-settings)
    * [Launch Settings](#launch-settings)
      * [How Launch Phases Work](#how-launch-phases-work)
      * [How to Add Custom Launch Phases](#how-to-add-custom-launch-phases)
    * [Popover Settings](#popover-settings)
    * [Floating Bar Settings](#floating-bar-settings)
      * [Enabling the Floating Bar](#enabling-the-floating-bar)
      * [Customizing the Floating Bar Call to Action](#customizing-the-floating-bar-call-to-action)
  * [Step 3: Add Content to the Sales Page](#step-3-add-content-to-the-sales-page)
    * [Configuring Content Blocks](#configuring-content-blocks)
    * [Content Block Settings](#content-block-settings)
    * [Reordering Content Blocks](#reordering-content-blocks)

To create your first Sellaporter sales page, follow this guide.

**NOTE:** This guide assumes that Sellaporter is already installed and configured in your WordPress install. If you need help with this, see the [[installing Sellaporter on WordPress|WordPress:-Installing-Sellaporter]] guide.



## Step 1: Create a New Sales Page

On your WordPress dashboard, click `Pages > Add New`.

![add new page](https://s3.amazonaws.com/f.cl.ly/items/0E22362P0R0u1h162w0d/Screen%20Shot%202016-04-11%20at%2012.50.44%20PM.png?v=738606a6)

Next, choose the "Sellaporter Time-Aware Sales Page" template from the "Templates" dropdown in the "Page Attributes" area at the right-hand side of the new page.

![choose template](https://s3.amazonaws.com/f.cl.ly/items/0P102M0A3t332K2A0C3F/sp-template.gif?v=76a073c0)

## Step 2: Configure the Sales Page

First, click into the "Settings" tab at the left-hand side of the content editing area.

![settings](https://s3.amazonaws.com/f.cl.ly/items/3w4228241v3k3Z25382L/Screen%20Shot%202016-04-11%20at%2012.58.39%20PM.png?v=d055c745)

### Page Settings

If you want to display an image at the bottom of the sales page, you can upload it here.

![bottom image](https://s3.amazonaws.com/f.cl.ly/items/192J2c3E3n2a1W342d01/Screen%20Shot%202016-04-11%20at%201.30.03%20PM.png?v=4870600c)

### Launch Settings

**NOTE:** This is one of the more important sections on a Sellaporter phase. Without these settings, the time-aware portion of the page will not work, and it will likely cause display issues.

To start, choose the start date of the launch for the product or service being offered by this sales page.

![launch settings](https://s3.amazonaws.com/f.cl.ly/items/3Z47070r2R2F2o002h1s/Screen%20Shot%202016-04-11%20at%201.00.57%20PM.png?v=eca24ef8)

Next, choose the end date of the launch.

In the next row, set the start time and end time for the sale. The time zone used is the same as the time zone set for your WordPress installation. (You can check and/or change your site's timezone by visiting `Settings > General` in your WordPress dashboard.)

**NOTE:** Set times with a 24-hour clock. For example, 5PM is 17:00.

**NOTE:** If the sale runs all day, set the start time to 0:00 and the end time to 23:59.

#### How Launch Phases Work

By default, Sellaporter has three launch phases:

* **Pre-Launch** — the page as rendered any time before the time and date set for the launch to begin
* **Launch** — the page as rendered any time between the launch starting time/date and the launch ending time/date
* **Post-Launch** — the page as rendered any time after the launch ending time and date

#### How to Add Custom Launch Phases

If necessary, Sellaporter supports additional launch phases. A custom phase can be set for a period of days leading up to a launch.

For example, if you want a general presale page to run most of the time, but for the three days prior to the launch you want to show additional info or a more time-sensitive call to action, you could create a custom phase that starts 3 days ahead and ends 0 days before, with special content shown only during that period of time.

![custom phase](https://s3.amazonaws.com/f.cl.ly/items/242i0e0G0l3R163z1J1v/Screen%20Shot%202016-04-11%20at%201.11.31%20PM.png?v=f969e71b)

### Popover Settings

The popover is an optional element that can be shown when calls to action are clicked. The text shown on the popover is editable through this settings screen.

![popover settings](https://s3.amazonaws.com/f.cl.ly/items/3v3P2E0P40473g1n3A1S/Screen%20Shot%202016-04-11%20at%201.13.32%20PM.png?v=11d5da02)

### Floating Bar Settings

Sellaporter supports a fixed top nav bar that floats along down the page with the user. It updates as a user scrolls through the sections to show their current location. Sections can be optionally added to the floating nav in their own content sections.

#### Enabling the Floating Bar

To enable the floating bar, check the "Show the floating bar?" box.

**NOTE:** The floating bar will still need to be added as a content section to be shown.

![floating bar settings](https://s3.amazonaws.com/f.cl.ly/items/1H1G3g0x3v3X2D1u0A21/Screen%20Shot%202016-04-11%20at%201.25.04%20PM.png?v=629046ee)

#### Customizing the Floating Bar Call to Action

The floating bar nav also supports a call to action button. Each phase can have its own call to action, or one call to action can be specified for multiple phases.

![floating bar cta](https://s3.amazonaws.com/f.cl.ly/items/3A2z132v070E0b1k1F2d/Screen%20Shot%202016-04-11%20at%201.28.06%20PM.png?v=3f1512df)

## Step 3: Add Content to the Sales Page

To add content to the sales page, click the "Sales Page Content" tab at the left-hand side of the content area.

### Configuring Content Blocks

Next, click the "Add Section" button and choose which type of block you'd like to add.

![add a content block](https://s3.amazonaws.com/f.cl.ly/items/0Z0O3W272t2k3P3q323N/Screen%20Shot%202016-04-11%20at%202.42.38%20PM.png?v=1284e6c4)

### Content Block Settings

Each block has settings, which allow you to choose which phases should display this block, and whether or not to include it in the floating nav bar.

![content block settings](https://s3.amazonaws.com/f.cl.ly/items/3K440L1b2M0W2Y3j2o2G/Screen%20Shot%202016-04-11%20at%202.45.33%20PM.png?v=0744507b)

Some blocks have additional settings. See each blocks wiki page for details.

### Reordering Content Blocks

Content blocks can be dragged and dropped into any order, as needed.

![content reordering](https://s3.amazonaws.com/f.cl.ly/items/2e2G3S0n2v0a190m1v0f/sp-reordering.gif?v=4d3507ac)

**NOTE:** To make reordering easier, collapse the blocks first. Click the top bar of a block to toggle its collapsed state.