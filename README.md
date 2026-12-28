# Search Concurrency Early Warning for Splunk

**Download:** [search-concurrency-early-warning-for-splunk_110.tgz](https://github.com/zmour/search_concurrency_early_warning_for_splunk/releases/latest)

Version 1.1.0 - Author: Ali Zemour (ali.zemour@gmail.com)

When a search head reaches its concurrency limit, scheduled searches are skipped and users wait, and the limit itself can rarely be raised on Splunk Cloud. This app shows the headroom per search head and per search type, forecasts saturation from the trend, lists skipped and queued searches with their reason, alerts before the limit is reached and simulates how spreading cron schedules would lower the peaks.

## Installation
Install from Splunkbase (or *Apps > Install app from file*) on the search head. The app works right after installation: there is nothing to configure, every page detects the data it needs.

Splunk Cloud Platform (Victoria or Classic) or Splunk Enterprise 9.2+. Install on the search head; nothing to configure.

## Pages
- **Overview**: flow map search heads → types → apps, headroom
- **Forecast**: 24h forecast
- **Cron simulation**: starts per minute and proposed spread

## How to use it
1. Read the headroom gauge and the skipped searches.
2. *Forecast* shows when the next saturation is likely.
3. Apply the proposed minutes of *Cron simulation* to the searches scheduled at minute 0.
4. Enable the 80% alert.

### Alerting
Every alert ships **disabled**. Open *Settings > Searches, reports, and alerts*, enable the ones you need and add actions:
- **Email**: built in, set the recipients.
- **Microsoft Teams**: use the built-in *Webhook* action with a Teams workflow URL.
- **ServiceNow event or incident**: install the *Splunk Add-on for ServiceNow* and add its *ServiceNow Event Integration* or *ServiceNow Incident Integration* action.

### Requirements and compatibility
Splunk Enterprise 9.2+ and Splunk Cloud Platform. The 3D flow map panel needs Dashboard Studio support for custom visualizations (Splunk Cloud 10.1.2507+ / Enterprise 10.2+); on older versions only that panel stays empty.

### Support
Developer supported. Contact: ali.zemour@gmail.com

## Third-party software
three.js (MIT), see LICENSES/three.js-LICENSE.txt.

## Release notes

### 1.1.0
- New icons.

## License

Apache-2.0. Bundled libraries keep their own license.
