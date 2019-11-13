## Banana 1.7.0

This release includes the following bug fixes and improvement:

1. Allow users to change URL setting of banana-int collection.
1. Fixed bug when loading saved dashboards from a remote Solr server.
1. Added new panels:
    * Significant Terms panel
    * Time Series panel
    * Graph panel
1. Added support for Travis CI
1. Using collections API instead of cores API to populate collections list

## Banana 1.6.26

This release includes the following bug fixes and improvement:

1. Enhance heatmap
    * Add axis and axis labels
    * Add axis grid and ticks
    * Add gradient legend and ranges
    * Fix heatmap transpose icon
    * Enhance positioning and padding of panel elements
    * Fix bettermap tooltip and hint text
1. Enhance hits panel
    * Add panel horizontal and vertical direction option
    * Fix metrics text and label overlap and margins
1. Fix bettermap render issue when resized
1. Fix jshint warnings

## Banana 1.6.25

This release includes the following bug fixes and improvement:
1. Remove the double URI encoding issue in Filter service. [#343](https://github.com/lucidworks/banana/pull/343)
1. Fix rounding issue in the relative mode of the Timepicker panel. [#346](https://github.com/lucidworks/banana/pull/346)

## Banana 1.6.24

This release includes the following bug fixes and improvement:
1. Fix the filter panel where we cannot add more than one filer when clicking on the plus icon.
1. Fix the Sankey panel. [#338](https://github.com/lucidworks/banana/pull/338)
1. Allow the Terms panel to have a horizontal bar chart. [#338](https://github.com/lucidworks/banana/pull/338)
1. Add Sankey hover/highlight effect. [#340](https://github.com/lucidworks/banana/pull/340)
1. Force diagram numerical node names fix. [#340](https://github.com/lucidworks/banana/pull/340)

## Banana 1.6.23

This release includes the following bug fixes and improvement:
1. Add new diagrams: D3 Sankey and Force panels ([#337](https://github.com/lucidworks/banana/pull/337) thanks! @iampeter)
1. Fix the overflow issue in Query panel.
1. Fix "to" field does not properly convert display of its text from ASCII.
1. Fix filter panel to display time filter in locale value, instead of UTC time.
1. Fix error when running grunt build.
1. Fix for Sunburst panel rendering issue in Firefox.
1. Fix for CSV exporting issue in Terms panel.
1. Fix for CSV exporting issue in Full Text Search panel, where a custom query does not take effect.
1. Fix the Filter panel querystring encoding bug when trying to add a filter manually.
1. Fix the delete saved dashboards issue in Solr 7+ (changing the delete method from using stream.body to POST /update with XML delete command).
1. Fix issues with BlobStore API (for Lucidworks Fusion) to add support for changes in Fusion 3.1 BlobStore API, which used for loading, saving, and searching dashboards.
1. Fix bugs in the default dashboards in Fusion 4.2:
    * Change to use `query` field instead of `query_s` field in the Metrics dashboard (`lucidworks-metrics.json`).
    * For the Signals dashboard (`lucidworks-signals.json`):
        * Change from `query_s` to `query` field.
        * Change from `type_s` to `type` field.
        * Change from `doc_id_s` to `doc_ids_s` field.
        * Remove `count_i` and `weight_d` fields.

## Banana 1.6.22

This release is for Fusion 4.2 which includes the following fixes:
* Fix the cross-site scripting (XSS) vulnerability in the Terms panel when hovering over the chart.
* Improve the Terms panel by using `stats` combining with `facet.pivot`, instead of `stats.facet`.
* Change the Search Analytics dashboard (`lucidworks-searchanalytics.json`) to use `query` field instead of `query_s` field.

## Banana 1.6.21

This release is for Fusion 4.1.1 which includes a minor bug fix for Search Analytics dashboard:
* Changing `fq=type_s:response` to `fq=type:response` due to the schema changed in signal collections.

## Banana 1.6.20

This release is for Fusion 4.1 which includes the followings:
1. Add three new dashboards for Fusion: Service Logs, Access Logs, and Combined Logs dashboards.
2. Service Logs dashboard will be the new default (home) dashboard in Fusion.
3. Add Sub-row feature to Table panel. Sub-row allows a specified field to be shown by itself in its own row for each event
in the table. You can also specify the maximum number of characters to be shown and the character offset number (from the
beginning of the line).
4. Fix the timepicker issue; date filter skip-back-one-day if browser time is behind UTC (SILK-345).
5. Fix RangeFacet panel so that it does not add a global filter when first initialized. Now when a range facet panel is
added to a dashboard, it will initially use the panel's settings, instead of creating a new range filter that effects the
whole dashboard.
6. Prevent duplicate filters from being repeatedly added to Filter panel (except for time filter). Now a user will not
see duplicate filters being added to the Filter panel, when clicking on the same filter in a chart for multiple times.
7. Allow duplicate for time filters, so that Histogram panel will work correctly.
8. Change default collection from `logs` to `system_logs` in config.js for Fusion 4.1.

## Banana 1.6.19

This release fixes a few minor bugs related to changes in Fusion 4.
1. In Search Analytics dashboard, change global fq from type_s:query to type_s:response.
2. Remove hard coded '/' prefix in query to load saved dashboards (due to change in Blob Store API).
3. Rename saved dashboards field "name" to use "id" instead (due to change in Blob Store API).

## Banana 1.6.18

This release includes bug fixes and adding support for changes in Blob Store API of Fusion 4. Here is the list of changes:
1.  Fix bug for Solr when saving and loading dashboards from the dashboard field defined as a multi-valued field.
2.  Rename index.html title from "Banana 3" to "Banana".
3.  Add Japan map.
4.  Update README for enabling CORS in Solr and add a sample webdefault.xml for Solr 6.
5.  Fix bug when loading saved dashboards from another Solr server.
6.  Fix rows=0 bug when exporting from Terms panel.
7.  Fix error when loading dashboard from blob due to '/' prefix in name.
8.  Fix IE 11 issues by replacing startsWith() and endsWith() with indexOf().
9.  Update Search Analytics dashboard for Fusion.
10. Add notes to Fusion Metrics dashboard telling users to enable metrics first.

## Banana 1.6.17

This release includes adding support for changes in Fusion 3.1 BlobStore API, which used for loading, saving, and searching dashboards. It also include the following bug fixes:
1. Fix "to" field does not properly convert display of its text from ASCII.
2. Fix issues with BlobStore API.
3. Fix filter panel to display time filter in locale value, instead of UTC time.
4. Fix error when running grunt build.

## Banana 1.6.16

This release makes some configuration changes to improve the integration of Banana with Fusion 3.0.0. The following is the list of changes:

1. All default settings and sample dashboards are set to use Fusion default query pipeline `/api/apollo/query-pipelines/_system/collections/` instead of `/api/apollo/solr/`.
2. In Fusion Signals Dashboard, the default collection is set to `default_signals`.
3. In Search Log Analytics Dashboard, the default collection is set to `default_log`.

## Banana 1.6.15

This release adds some changes and fixes to work with Fusion's Blob Store API correctly.

## Banana 1.6.14

This release includes the change to dashboard saving / loading functionalities for Fusion. Now Fusion's Blob Store API will be
used to save, load, delete, and search dashboards. We will not need to create `system_banana` collection in Fusion anymore, and
also, we will not use the default index pipeline and query pipeline for the dashboard operations.

## Banana 1.6.13

This release adds protractor tests to cover basic tasks. The tests only work with Fusion for now.

## Banana 1.6.12

NOTES about the skipped version numbers: we want to synchronize the code base between the two branches: _develop_ and _fusion_.
Previously the _develop_ branch was used by the community to contribute code, while the _fusion_ branch was used for Lucidworks
Fusion. There were some conflicting codes between the two branches, which now have been resolved in this version. That is
the reason why we have to skip the version numbers, so that both branches are in sync. The only different between
them now are _config.js_ (which contain the app settings) and the dashboard _default.json_ (which is the first sample dashboard
shown after installing the app).  

This release includes the following key new features and improvements:

1.  Unify the code base between _develop_ branch and _fusion_ branch.
2.  Fix multiple hosts issue [#279](https://github.com/lucidworks/banana/pull/279)
3.  Add countDistinct and cardinality for hits stats [#269](https://github.com/lucidworks/banana/pull/269)
4.  Add SUM aggregate function to Histogram panel [#252](https://github.com/lucidworks/banana/pull/252)
5.  Query panel / Add reset action to set filter to *:* [#183](https://github.com/lucidworks/banana/pull/183)
6.  Better map auto fit option / icon [#242](https://github.com/lucidworks/banana/pull/242)
7.  Fix JS minify (grunt task) error in RangeFacet panel.
8.  Fix bug in RangeFacet panel: sometimes auto-interval will return facet.range.gap = 0
9.  Fix all jshint errors.
10. Improved Scatterplot panel, now we can add bubble and colors.
11. Improved Hits panel, now we can include more than one metric like avg, min, max, in addition to count.
12. Add sorting to dashboard drop-down collections picker
13. Add pagination to Load Dashboard menu.

## Banana 1.6.0

Banana 1.6.0 contains many new features, new panels, enhancements and bug fixes to improve the overall user experience
and stability. Thank you to our growing community for your suggestions and contributions! Please continue sending us
your feedback, so that we can further extend and improve Banana!

This release includes the following key new features and improvements:

1.  Hits panel can now show a stats value (e.g. min, max, mean, and etc).
2.  Publish Banana WAR to Maven Central. [#203](https://github.com/lucidworks/banana/pull/203)
3.  Fix d3.tip module.
4.  Add a D3 Bar Chart panel. [#175](https://github.com/lucidworks/banana/pull/175)
5.  Add an option to ignore stop words (English) in Tag cloud panel. [#174](https://github.com/lucidworks/banana/pull/174)
6.  Add Antarctica to the World map in Map panel. [#173](https://github.com/lucidworks/banana/pull/173)
7.  Add Sunburst panel. [#169](https://github.com/lucidworks/banana/pull/169)
8.  Add banana-int conf directory to support Solr 5.x.
9.  Add export option to Terms panel. [#228](https://github.com/lucidworks/banana/pull/228)
10. Various bug fixes and improvements:
    - Remove unused ajax-solr library.
    - JSHint fixes. [#223](https://github.com/lucidworks/banana/pull/223)
    - Update filesaver.js to the latest version . [#222](https://github.com/lucidworks/banana/pull/222)
    - Translation of field names in Table micropanel. [#221](https://github.com/lucidworks/banana/pull/221)
    - Allow human-friendly translations for facet fields to be defined on a per-dashboard basis. [#217](https://github.com/lucidworks/banana/pull/217)
    - Update browser window/tab title to reflect current dashboard title. [#215](https://github.com/lucidworks/banana/pull/215)
    - JS Docs for underscore.extended.js + kbn.js in src/app/components. [#206](https://github.com/lucidworks/banana/pull/215)
    - Method documentation & typo clean-up in kbn.js. [#205](https://github.com/lucidworks/banana/pull/205)
    - Fix IE bug in Map panel. [#204](https://github.com/lucidworks/banana/pull/204)
    - Fix Terms panel bug: exclude_filter value change to empty. [#197](https://github.com/lucidworks/banana/pull/197)
    - Centralize downloading / exporting response data. [#227](https://github.com/lucidworks/banana/pull/227)

## Banana 1.5.0: Released on 2 January 2015

This release includes the following key new features and improvements:

1. _Multi queries support_ for all panels.
2. A new _Multi-series panel_ based on D3.js provides a way to visualize more complex datasets, such as stock prices.
3. A new _Tag Cloud panel_ helps you to easily create a tag or word cloud from your data using facet count.
4. Various bug fixes and improvements:
    - Fix warnings and errors with grunt jshint. [PR #47](https://github.com/LucidWorks/banana/pull/47)
    - Support log axis for _Terms panel_ panel. [PR #56](https://github.com/LucidWorks/banana/pull/56)
    - Added 'Info' tab to panels that displays rich and customized help messages. [PR #57](https://github.com/LucidWorks/banana/pull/57)
    - Remove "Missing" and "Other" as default options in _Terms panel_.
    - Edit regex in urlLink filter to allow * (ampersand) [Issue #64](https://github.com/LucidWorks/banana/issues/64)
    - Fix individual tooltip in _Range Facet panel_.
    - Fix issue when exporting dashboard to file in Safari.

## Banana 1.4.0: Released on 15 September 2014

Banana 1.4.0 contains many new features, new panels, enhancements and bug fixes to improve the overall user experience and stability. Thank you to our growing community for your suggestions and contributions! Please continue sending us your feedbacks, so that we can further extend and improve Banana!

This release includes the following key new features and improvements:

1. Banana 1.4.0 provides much improved performance - by better utilizing Solr's caches in _Timepicker Module_. This improvement is discernable in the Relative and Since time modes.
2. A new _Full Text Search_ panel provides a more traditional search interface to view textual data.
3. Enhancements to the _Table_ panel improve performance and user experience:
    * Sorting option can now be turned off in order to speed up the search results returned from Solr.
    * A particular column - corresponding to a URI field - can be set as the hyperlink column. When set, this value will become clickable and linked to a specific URI.
    * You can now display images inside a table column.
4. In the _Range Facet_ panel, users now have the ability to set the chart's precision automatically or manually.
5. In the _Terms_ panel, chart colors can be customized by changing the default color template or by using field values as colors.
6. It is now possible to load and save a dashboard to Gist.
7. We have fixed the Solr server location for the banana-int collection, the internal collection that stores dashboards. Now banana-int should be located on the same Solr server as specified in Solr Settings in the Dashboard configuration. You do not have to manually edit config.js file anymore.
8. The dashboard contains a new button that enables users to quickly create a new dashboard from templates. Currently, we provide two default templates: a time-series dashboard template and a non time-series one.
9. The _Histogram_ panel no longer requires you to set a time field; as logically expected, it will get the time field from the _Timepicker_ panel.
10. We have enhanced the usability by allowing you to specify custom help messages inside each panel. You no longer need to use a separate _Text_ panel for this purpose. Instead, you can now embed information and instructions within each panel in the dashboard to better communicate with your users.

## Banana 1.3.0: Released on 10 June 2014

Banana 1.3.0 improves on its already powerful capability to visualize and interpret generalized time series data (banana is not only used to search log files, but also visualize social media streams, call center logs, medical records, and etc.). It starts leveraging the power of D3.js (data-driven documents) and provides new panels and enhancements, while also allowing visualization of non-time series data. Key new features include:

1. Stats and aggregations are now available in the _Terms_ and _Map_ panels. In addition to count mode, you can now visualize stats such as mean, max, min, sum, etc.
2. A new _Range Facet_ panel allows you to visualize and graphically explore distributions on numeric fields, with selections being reflected across the entire dashboard.
3. A new _Heatmap_ panel provides for visualization of the powerful pivot faceting capability of Solr.
4. A new _Ticker_ panel provides a stock ticker like representation of trends in your time series data.
5. The _Export_ functionality in the the _Table Module_ has been optimized for vastly improved performance and now allows you to export only a subset of the fields in the returned documents.
6. Previous versions required a _Timepicker_ and time fields set in all panels for them to work. We have cleaned up the code so that it will now work without a _Timepicker_ and a time filter, which will help visualize non-time series data. The time field provided in the _Timepicker_ is used by all panels.
7. General improvements in the UI and in-product help documentation makes Banana 1.3.0 easier to use.
8. The directory structure is now cleaned up and legacy files have been removed. Instructions for enabling CORS in Solr and for setting the schema/config for banana's internal collections are now  contained in the _resources_ directory. 

## Banana 1.2.0: Released on 11 May 2014

Following release 1.1.0, we have addressed a number of user requests, including:

1.	This release provides panels for representing geo-spatial data—a _map_ module that provides a heat map-style representation based on two-letter country codes or US state codes, and a _bettermap_ module that provides a clustered representation of location (_LatLonType_) data.
2.	The _Table Module_ now has a Save button that enables you to save to csv, JSON or XML formats so that you can use other tools like MS Excel for further analysis. The number of rows downloaded will be equal to number of “pageable” hits configured in the _Paging_ tab within the _Table Panel Configuration Menu_ (accessed by clicking on the cog wheel icon near the top right of the table panel).
3.	You can now control whether a dashboard can be saved and/or edited from the _Editable_ checkbox in the _General_ tab, and the _Controls_ tab, both within the _Dashboard Configurator_ (accessed from the cog-wheel icon to very top and right of dashboard).
4.	We have added a _hits_ panel that provides you with the number of matching results returned while using the global query parameters. This is useful if you want to make the number prominent or if you are not using the histogram panel prominently.
5.	You can now provide additional _Global Query Parameters_ that apply to all panels of the dashboard from the _Solr_ tab in the _Dashboard Configurator_. Among other uses, this feature is invaluable for:
    *	Specifying a custom query parser (Solr query parameter: &defType) or search handler (&qt)
    *	Specifying a user type for use in custom business rules at the Solr server.
    *	Specifying default search fields (&df)
6.	We fixed a bug in the _values_ mode within the _histogram_ module, where missing values were previously assumed to be zero. This led to jagged graphs when the “group by” option was used. We no longer set them to zero but rather have the individual lines skip the missing values.
7.	In the _Absolute Time_ and _Since_ modes, the _timepicker_ used to skip back one day if your browser time was behind UTC. This issue has now been fixed.
8.	Banana 1.1.0 hardcoded certain default search fields (df's) to work with our LogStash output writer. Specifically, it hardcoded a df=message. This means that your old dashboards may not be fetching query results with Banana 1.2.0, though they were doing so with 1.1.0. To fix this, add a _Global Query Parameter_ &df=message (or whatever field you want to search on) within the _Dashboard Configurator._ Alternately, you can set the default search field in your solrconfig (recommended).  


## Banana 1.1.0 is here!

We have added a number of exciting new features and fixed key issues, including:

1. You can now add a _Filtering panel_ that supports global filter queries (fq's). Now, if you click on a facet in the terms panel, the results will be filtered for that particular value.
2. The _terms_, _histogram_ and _table_ modules allow you to specify a panel-specific filter query (within the _Query Tab_ while configuring the panel) allowing greater flexibility in designing dashboards.
3. The _inspector_ icon on these panels shows the Solr query, which is very useful for debugging dashboards.
4. The _Histogram_ module allows you to plot values in addition to counts. It also allows you to group values by another field. This would be useful if for example you plot CPU utilization over time and want to group by hostname.
5. The sort operation in the _Table_ module is now fixed and works correctly on single-valued fields.
6. We have refactored the code to enable easier addition of new modules and fixes to existing modules.

### Changes to your dashboards
If you created dashboards for Banana 1.0.0, you did not have a global filtering panel. In some cases, these filter values can be implicitly set to defaults that may lead to strange search results. We recommend updating your old dashboards by adding a filtering panel. A good way to do it visually is to put the filtering panel on its own row and hide it when it is not needed.