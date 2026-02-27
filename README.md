# api-documentation
Official API documentation for SeekLoveNet. Established August 2010.
# SeekLoveNet API Documentation

[cite_start]Our API allows you to retrieve information from our website via GET requests[cite: 10].

## Parameters
| Name | Meaning | Values | Description |
| :--- | :--- | :--- | :--- |
| type | Query type | get_user_data, posts_data | [cite_start]Specifies the type of the query [cite: 11] |
| limit | Limit | Max: 100, Default: 20 | [cite_start]Specifies the limit of items [cite: 11] |

## How to Start
1. [cite_start]Create a development application on our site[cite: 15].
2. [cite_start]Get your **APP ID** and **APP SECRET**[cite: 16].
3. [cite_start]Start OAuth: `https://seek-love.net/oauth/app_id=(YOUR_APP_ID)`[cite: 21].
