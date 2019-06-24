# I. API Access and General Usage

## Prerequisites
To gain access to the system you must have a Monopond user account that is subscribed to a Fax Plan and a Numbers Plan.

## API Web Service
The API is available as a RESTful Web Service and uses `JSON` format for the request and response body.

To access the API, use the following URLs:

- Test environment: Please contact support to access the test environment
- Production environment: https://api.monopond.com

## Building a Request

### Authorisation Headers
The Incoming Fax API uses bearer tokens to authorise users on the platform. 

To generate a token, log in to your account then go to Account Settings > Profile > API Tokens. 

Once you have an API token, you can use it to send requests to the API. Simply add an authorization header in your requests:

`Authorization: Bearer your_api_token`

### Accept Header
Your requests must contain an accept header for `application/json`:

`ACCEPT: application/json`

# II. Function Definitions
## Fax Numbers
To be able to receive messages, you must first own a fax number. These API functions will allow you to subscribe and unsubscribe fax numbers. 

### Show Available Locations/Areas
#### Description
This function allows you to see the locations of fax numbers enabled for your account. 

#### Request
- URL: `/api/v1/number/available-location`
- Method: GET

#### Response
- Status: `200 OK`
- Body: List of Available Location Objects

**Available Location:**

| Name | Type | Description |
| --- | --- | --- |
| **area** | [*Phone Number Area*](#phone-number-area) | The phone number area/location |
| **cost** | *BigDecimal* | The monthly cost of a number for the specific location |
| **currency** | *Currency* | The currency for the monthly cost |
| **allowedToUseCredits** | *Boolean* | Indicates whether number credits can be used to pay for numbers for the specific location |

<a name="phone-number-area"></a>**Phone Number Area:**

| Name | Type | Description |
| --- | --- | --- |
| **id** | *Long* | The id for the phone number area |
| **name** | *String* | The area/location name (this is usually the city name) |
| **areaPrefix** | *String* | The local prefix for the number |
| **country** | *String* | The country name where the area belongs to |
| **countryPrefix** | *String* | The country prefix for the number |

**Sample Response Body:**
```json
[
    {
        "area": {
            "id": 107,
            "name": "Whitby",
            "areaPrefix": "289",
            "areaGroup": {
                "id": 1,
                "type": "PROVINCE",
                "name": "Ontario"
            },
            "country": "Canada",
            "countryPrefix": "1",
            "_entityType": "NumberArea"
        },
        "cost": 0.22,
        "currency": "USD",
        "allowedToUseCredits": true
    },
    {
        "area": {
            "id": 108,
            "name": "Coniston",
            "areaPrefix": "705",
            "areaGroup": {
                "id": 1,
                "type": "PROVINCE",
                "name": "Ontario"
            },
            "country": "Canada",
            "countryPrefix": "1",
            "_entityType": "NumberArea"
        },
        "cost": 0.22,
        "currency": "USD",
        "allowedToUseCredits": true
    }
]
```

### Show Available Numbers
#### Description
This function allows you to see the list of available numbers for a specified location/area id.

#### Request
- URL: `/api/v1/number/area/{areaId}/available-number`
- Method: GET

**Request Parameters:**

| Name | Required | Type | Description |
| --- | :---: | --- | --- | 
| **areaId** | **X** | *Long* | The area ID for the number |
| **max** |  | *Integer* | The maximum number of records to fetch; Default: 10 |


#### Response
- Status: `200 OK`
- Body: List of Available Number Objects

**Available Number:**

| Name | Type | Description |
| --- | --- | --- |
| **number** | String | The phone number |
| **numberArea** | [*Phone Number Area*](#phone-number-area) | The area of the specific phone number |

**Sample Response Body:**
```json

[
    {
        "number":"61290000001",
        "numberArea":
        {
            "id":24,
            "name":"Sydney",
            "areaPrefix":"29",
            "areaGroup":null,
            "country":"Australia",
            "countryPrefix":"61",
            "_entityType":"NumberArea"
        },
        "_entityType":"AvailableNumberDisplayDto"
    },
    {
        "number":"61290000002",
        "numberArea":
        {
            "id":24,
            "name":"Sydney",
            "areaPrefix":"29",
            "areaGroup":null,
            "country":"Australia",
            "countryPrefix":"61",
            "_entityType":"NumberArea"
        },
        "_entityType":"AvailableNumberDisplayDto"
    }
]
```