# CoronaTab API
We use a public REST API to fetch all the data in our Dashboard. 
Feel free to use our API for your needs as long as you behave well and credit CoronaTab and the Data Sources we use ourselves :) 

All endpoints are cached for 1 Hour through Cloudflare. We purge the cache if the data has updated.
We have Origin CORS policies set to only allow coronatab.app domain, so you won't be able to access our API directly from any site, therefore we encourage you to fetch the data and store it on your server, or another option is to setup a Reverse proxy.

If you have any problem with the API please create an Issue and we will discuss possible solutions.

## Host
`https://api.coronatab.app`

## Locales / Language
We plan to support as many languages as possible. Currently the API will look at `Accept-Language` header and try to serve the content in that language. You can override that by setting `Content-Language` header when making the request. If we don't have a translation for any of the entities we will always fall back to English.

## Endpoints
All responses are going to have higher level `data` object that will wrap the results:
```
{
    "data": ...
}
```
### Places Types
`GET /places/types`

Response:
```json
{
    "data": [
        {
            "id": "planet",
            "name": "Planet"
        },
        {
            "id": "country",
            "name": "Country"
        },
        {
            "id": "region",
            "name": "Region"
        },
        {
            "id": "city",
            "name": "City"
        }
    ]
}
```
### Places
`GET /places`

Relationships:

`children` - All the child places of the place e.g. Cities of a Region, Regions of a Country

Query String parameters:
```
typeId?: PlaceTypeId
include?: Relationship[] - Relationship to include. `?include[]=children&include[]=...`
limit?: number - Pagination limit
offset?: number - Pagination offset
name?: string - Fuzzy search places by name
```

Response:

```
{
    "data": [
        {
            "id": "united-kingdom",
            "typeId": "country",
            "alpha2code": "GB",
            "alpha3code": "GBR",
            "dataSource": "https://www.gov.scot/coronavirus-covid-19/",
            "location": {
                "type": "Point",
                "coordinates": [
                    -3.19243272249992,
                    55.1916161155
                ]
            },
            "population": 67886011,
            "parentId": "earth",
            "latestData": {
                "date": "2020-03-26",
                "cases": 11658,
                "deaths": 578,
                "recovered": 135
            },
            "children": [
                {
                    "id": "united-kingdom-birmingham",
                    "typeId": "region",
                    "location": {
                        "type": "Point",
                        "coordinates": [
                            -1.88584835476777,
                            52.4764612908559
                        ]
                    },
                    "dataSource": "https://www.arcgis.com/sharing/rest/content/items/b684319181f94875a6879bbc833ca3a6/data",
                    "latestData": {
                        "date": "2020-03-27",
                        "cases": 290,
                        "deaths": 0,
                        "recovered": 0
                    },
                    "name": "Birmingham"
                }
            ]
        }
    ]
}
```

### Places Data
