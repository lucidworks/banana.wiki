In this tutorial, we are going to show you how to build a new custom panel in Banana dashboard.

- Copy this [template_panel](xxx) directory to [banana/src/app/panels/](xxx) and rename it to reflect the functionality of our panel. For example, in this tutorial, we will create a custom panel that draw a bar chart using D3.js, so let's name this panel, bar, and rename the directory accordingly.

- Inside the bar panel directory, we should see three files:
  1. editor.html  - this is the view code for the panel's settings page.
  2. module.html  - this is the view code (visual representation on the dashboard) of the panel.
  3. module.js    - this is where we define the panel's controller code.

- Let's define the settings for the bar panel. To keep it simple, we will only define two settings. First setting is the field for displaying values on the bar chart. And second setting is the number of rows that we want to retrieve results from Solr. Here is the code for editor.html:

        <div class="row-fluid">
            <div class="span3">
                <label class="small">
                    Field for displaying values <tip>Specify a field to show values on the bar chart</tip>
                </label>
                <input type="text" class="input-small" bs-typeahead="fields.list" ng-model="panel.field" ng-change="set_refresh(true)">
            </div>
            <div class="span2">
                <label class="small">
                    Number of Rows <tip>Specify a number of rows to retrieve the result set.</tip>
                </label>
                <input class="input-small" type="number" ng-model="panel.max_rows" ng-change="set_refresh(true)">
            </div>
        </div>

- And this is what the bar panel's settings page (editor.html) looks like:
    <figure 01>

- Next, let's edit module.html to display the bar chart on the dashboard. We can also include CSS code to customize the chart stylings. Here we will specify two stylings; one for 'rect' element to show the chart in steel blue color, and the other for 'text' element to show the text color on the chart in white. Here is the code for module.html:

        <div ng-controller="bar" ng-init="init()">
            <style>
                bar-chart rect {
                    fill: steelblue;
                }
                bar-chart text {
                    fill: white;
                    font: 10px sans-serif;
                    text-anchor: end;
                }
            </style>
            <bar-chart></bar-chart>
        </div>

- Note that <bar-chart> is an AngularJS directive that we will define in the next step. This directive is responsible for drawing our chart (the presentation layer).

- Edit module.js

- Add the new panel name to panel_names array in [banana/src/config.js](xxx), so that it will show up in the drop-down box in the "Add Panel" interface.

        panel_names: [
            'bar',
            ...
        ]

