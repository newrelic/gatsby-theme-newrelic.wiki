# Theme Event Data & Instrumentation

<!-- toc -->
- [Theme Event Data & Instrumentation](#theme-event-data--instrumentation)
  - [New Relic Browser Agent Events](#new-relic-browser-agent-events)
    - [Event data](#event-data)
    - [Action Name](#action-name)
    - [Browser Instrumentation Example](#browser-instrumentation-example)
  - [Tessen Events](#tessen-events)
    - [Event data](#event-data-1)
    - [Tessen Instrumentation Example](#tessen-instrumentation-example)
  - [Google Analytics](#google-analytics)
    - [Event data](#event-data-2)
    - [Additional Properties](#additional-properties)
    - [Tracking Country specific sites](#tracking-country-specific-sites)
  - [Testing Locally](#testing-locally)

<!-- tocstop -->

![docs-analytics](https://user-images.githubusercontent.com/2952843/115787443-0e393d00-a377-11eb-9c7f-31e8d21871ae.png)

This page outlines the event data and instrumentation approach for the Docs Site. There are several different ways to view this data
to track site behavior and other site analytics. If you work for New Relic and have questions on how this data is used,
where it's available in NR1 Dashboards or Amplitude or GA, please reach out the Developer Enablement help channel in Slack for assistance.





## New Relic Browser Agent Events

⚠️ Most Browser Agent Events are now deprecated, we only collect Browser PageView events currently

This site uses [New Relic browser monitoring](https://docs.newrelic.com/docs/browser/browser-monitoring/getting-started/introduction-browser-monitoring)
to track specific events on the site.

### Event data

these attributes are attached to each action.

| attribute| definition     |
|----------|----------------|
| `path`   |the path requested for that url |
| `title`  | title of page                |
| `locale` | the language selected for that page |
| `mode`   | "dark" or "light" mode of the UI    |

### Action Name

|ActionName |Action Trigger|
|-------|------------------|
|`error404` | occurs when a user lands on a 404 page|
|`404_redirect`| occurs when a specified URL is redirected to a 404 page|
|`swiftypeSearch_input`| occurs when a user inputs a search into the global search bar|
|`swiftypeSearchResult_click`| occurs when a search result is clicked |
|`createAnIssue_click`| occurs when the create issue button is clicked|
|`editThisPage_click`| occurs when edit page button is clicked |
|`feedback_click`| occurs when the yes / no feedback buttons are clicked|
|`copyCodeBlock_click`| occurs when the copy code block button is clicked|
|`hash_request`| occurs when a page header link that contains a `#` is clicked|
|`tableOfContents_click `| occurs when a link in the On this page menu is clicked|
|`externalLink_click`| occurs when a external link is clicked. Use `navInteractionType` attribute to filter for nav-related clicks|
|`internalLink_click`| occurs when an internal link is clicked. Use `navInteractionType` attribute to filter for nav-related clicks|
|`navInteraction`| occurs when the left nav is filtered via text input, when a menu item is toggled open/closed.|
|`localeDropDownClick`| occurs when a locale button is clicked from the Global Header Dropdown|
|`darkModeToggleClick`| Occurs when the Dark Mode toggle button is clicked |
|`relatedResourcesLinkClick`| Occurs when a related resource link is clicked. has a property of href and currentUrl |

### Browser Instrumentation Example

The `gatsby-theme-newrelic` module includes hooks that wrap the `browser.addPageAction()` api. You can see an example of how they are implemented here:
 - ~~[useIntrumentedData](https://github.com/newrelic/gatsby-theme-newrelic/tree/develop/packages/gatsby-theme-newrelic#useinstrumenteddata)~~
    - ⚠️ We have deprecated the `useInstrumentedData` hook, please use `useInstrumentedHandler`
 - [useInstrumentedHandler](https://github.com/newrelic/gatsby-theme-newrelic/tree/develop/packages/gatsby-theme-newrelic#useinstrumentedhandler)

In the component you want to add a page action, simply import using:
```
import { useIntrumentedData, useInstrumentedHandler } from '@newrelic/gatsby-theme-newrelic';
```

## Tessen Events

Tessen is New Relic’s JavaScript library for tracking and distributing data about events within the New Relic
One platform and external sites (such as [newrelic.com](https://newrelic.com/) or [docs.newrelic.com](https://docs.newrelic.com))
to third-party and database endpoints via the Segment.io API.

### Event data

|EventName| Event Trigger|
|----------|---------------|
`TTHEME_ThemePageView_themeView`| occurs when a docs page is viewed|
`TTHEME_CodeBlock_copyCodeBlockClick` | occurs when the copy code block button is clicked|
`TTHEME_CreateIssue_createAnIssueClick` | occurs when the Create Issue button is clicked |
`TTHEME_EditPage_editThisPageClick` | occurs when the Edit this Page button is clicked |
`TTHEME_ExternalLinkClick_gatsbyTheme` | occurs when a Link to an external site is clicked |
`TTHEME_InternalLinkClick_gatsbyTheme` | occurs when a Link to an internal site is clicked |
`TTHEME_TableOfContents_tableOfContentsClick` | occurs when a link in the Table of Contents is clicked |

### Tessen Instrumentation Example
The `gatsby-theme-newrelic` module includes a [useTessen](https://github.com/newrelic/gatsby-theme-newrelic/tree/develop/packages/gatsby-theme-newrelic#usetessen).

In the component you want to add a page action, simply import using:
```js
import { useTessen } from '@newrelic/gatsby-theme-newrelic';
```
Within your components scope:

```js
const CustomComponent = () => {
  const tessen = useTessen();
```

Then use the hooks `track()` function and set an `eventName`, `category` and `attributes` as required. You can perform this any callback function, for example `onClick()`:

```js
onClick={(e) => {
    tessen.track({
        eventName: 'signupButtonClick',
        category: 'SignupButton',
        attribute1: e.target.value,
    });
}}
```

Requirements:
 - `eventName` value needs to be in Camel Case
 - `category` value needs to be in Title Case

#### Debugging

To make sure Tessen is working correctly, you can alter the debug level either in your script or in your Browsers DevTools Console:
```bash
> window.Tessen.debugLevel(2)
tessen.min-1.3.0.js:202 Set debug level to 2 (verbose)
< 2
```

When you perform actions instrumented by Tessen, they should now log to the console.


## Google Analytics
When a user has not agreed to cookie consent (either by selecting No or not selecting anything), Google Analytics is used to anonymously track basic analytics like page views, sessions, etc. If a user has agreed to cookie consent, Tessen data is forwarded from Segment to the same Google Analytics account.

### Event data

Google Analytics is used for general site analytics e.g. sessions, page views, etc as well as tracks several event actions. Any Tessen event data is also sent to Google Analytics.

In addition to Tessen event data, Google Analytics event data also includes:

|Category| Action Trigger|
|----------|-------------|
`cookie_consent` |occurs when a user selects `No` in cookie consent dialog. The event action is named `opt_out`. |

### Additional Properties

|Name| Definition|
|-----|----------|
|`path`| the path requested for that url|
|`searchTerm`|search input|
|`totalResults`|count of the number of results from the swiftype search|
|`href`| full href value for either external links|
|`title`| title of page|
|`component`|component where this action is taking place|
|`feedback`|"positive" or "negative"|
|`modified`|whether the code was modified or not in the codeblock|
|`hash`| hash value attached to path|
|`locale`| the language selected for that page|
|`mode`| "dark" or "light"|

### Tracking Country specific sites

The Docs Site stores localized country specific files found in the [i18n directory](https://github.com/newrelic/docs-website/tree/develop/src/i18n). These files make up the site content for a language specific version of the Docs Site.

To track the traffic to these pages you can do the Following in GA.

1. Click on + Add Segment
2. Select NEW Segment
3. Set your Conditions
4. Select all Pages for docs/{country_code/

## Testing Locally

New Relic Browser monitoring is instrumented using the [gatsby-plugin-newrelic](https://github.com/newrelic/gatsby-plugin-newrelic). The only requirement to test Tessen and Browser instrumentation locally, is that the `GATSBY_NEWRELIC_ENV` is set to match one of the configuration options in [gatsby-config.js](https://github.com/newrelic/docs-website/blob/b40f01cdf2feb98b490c41f7a16fbcbefcd5a3a5/gatsby-config.js#L178). 

For the Docs site, you can use the following command:

```bash
GATSBY_NEWRELIC_ENV=staging yarn develop
```
