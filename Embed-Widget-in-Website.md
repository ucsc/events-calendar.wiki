This page documents the process for embedding a list of events into a website. UC Santa Cruz uses WordPress, Drupal and WCMS. The process is similar for all three platforms.

### Events Calendar Widget Builder

The [UCSC Events Calendar](https://calendar.ucsc.edu/) has a Widget Builder which can be accessed at the bottom of the right-hand sidebar.

![Selection_001](https://user-images.githubusercontent.com/1000543/217919948-9735e414-04af-4ddc-b1e0-2991a30b5553.png)

Clicking this link will bring you to the **Widget Builder** page where you will be met with a series of prompts to customize your embed. Customize your widget using this form. However, **there are a few items to pay special attention to:**

* **Template:** the "branded" UC Santa Cruz templates can be selected under the `Template:` drop down menu.
* **Groups:** If you are creating a widget specific to a UC Santa Cruz group, be sure to select your group in the `Groups:` drop down menu. Also note that multiple groups may be selected.
* **Include Styles:** Be sure the `Include Styles:` box is checked so that UC Santa Cruz's branding styles will be included.

### Preview Widget

Once you select your options in the Widget Builder form,, a good practice is to preview the widget using the `Preview Widget` button at the bottom of the form. 

### Generate Embed Code

When you are satisfied with your widget preview, click the `Generate Embed Code` button at the bottom of the Widget Builder form.

This will generate an embed script that can be copied and pasted into your website.

#### Bonus: Remove Localist branding footer

The default embed code includes a footer that brands your embed as coming from Localist. Prior to copying the embed code, you may remove this branding footer. Select all the code between `<div id="lclst_widget_footer">` and its closing `</div>`, including the `<divs>` themselves, and delete it. 
