The app is setup to create 3 possible build variants: Debug, Internal, Release. In general, Debug builds point to our staging/QA servers, Internal points to Thor, and Release point to production.

| API | Code | Docs |
|-----|------|------|
| Northstar | [NorthstarAPI.java](https://github.com/DoSomething/LetsDoThis-Android/blob/master/app/src/main/java/org/dosomething/letsdothis/network/NorthstarAPI.java) | [NS docs](https://github.com/DoSomething/northstar/blob/dev/documentation/README.md) |
| Phoenix | [PhoenixAPI.java](https://github.com/DoSomething/LetsDoThis-Android/blob/master/app/src/main/java/org/dosomething/letsdothis/network/PhoenixAPI.java) | [PHX docs](https://github.com/DoSomething/phoenix/wiki/api) |

## Authentication

* **POST** `northstar.dosomething.org/v1/auth/register?create_drupal_user=1` -- User register
* **POST** `northstar.dosomething.org/v1/auth/token` -- User login
* **POST** `northstar.dosomething.org/v1/auth/invalidate` -- User logout

## Profile

* **POST** `northstar.dosomething.org/v1/users/:id/avatar` -- Upload user avatar
* **GET** `northstar.dosomething.org/v1/users/_id/:id` -- Get a user's profile info (ie: name, photo, location)
* **GET** `northstar.dosomething.org/v1/signups?count=100` -- Get a user's campaign activity

## Campaigns

* **GET** `www.dosomething.org/api/v1/campaigns.json?term_ids=:tid&page=:page_num` -- Get campaigns for a single cause
* **GET** `www.dosomething.org/api/v1/campaigns/:campaign_id.json` -- Get details on a single campaign
* **GET** `www.dosomething.org/api/v1/reportback-items.json?load_user=true&status=:status&campaigns=:campaigns&count=:count&random=false&page=:page` -- Get campaign reportback photos for the galleries

## Actions

* **POST** `northstar.dosomething.org/v1/signups` -- Submit campaign signup
* **POST** `northstar.dosomething.org/v1/reportbacks` -- Submit campaign reportback

## News API

The URLs used to populate the news feed are set in [ConfigModule.java](https://github.com/DoSomething/LetsDoThis-Android/blob/master/app/src/main/java/org/dosomething/letsdothis/react/ConfigModule.java#L32)

* **GET** `https://live-ltd-news.pantheon.io/api/get_posts?count=50`

For more info, see: https://github.com/DoSomething/LetsDoThis-iOS/wiki/DS-News