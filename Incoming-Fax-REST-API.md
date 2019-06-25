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

`Accept: application/json`

# II. Function Definitions
**Fax Numbers**

To be able to receive messages, you must first own a fax number. These API functions will allow you to subscribe and unsubscribe fax numbers. 

## Show Available Locations/Areas
### Description
This function allows you to see the locations of fax numbers enabled for your account. The area ID is needed to view the list of available numbers for subscription.

### Request
- URL: `/api/v1/number/available-location`
- Method: GET

### Response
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

## Show Available Numbers
### Description
This function allows you to see the list of available numbers for a specified location/area id. These available numbers are the numbers that you can subscribe to and receive fax from.

### Request
- URL: `/api/v1/number/area/{areaId}/available-number`
- Method: GET

**Request Parameters:**

| Name | Required | Type | Description |
| --- | :---: | --- | --- | 
| **areaId** | **X** | *Long* | The area ID for the number |
| **max** |  | *Integer* | The maximum number of records to fetch; Default: 10 |


### Response
- Status: `200 OK`
- Body: List of Available Number Objects

**Available Number:**

| Name | Type | Description |
| --- | --- | --- |
| **number** | *String* | The phone number |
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

## Show Subscription
### Description
This function allows you to see the list of your plan subscriptions. One of the prerequisites for subscribing to a phone number is that your account must be subscribed to a phone number plan. The subscription, particularly the product subscription ID for "phone number", is needed to subscribe to a fax number.

### Request
- URL: `/api/v1/subscription`
- Method: GET

### Response
- Status: `200 OK`
- Body: Subscription Object

**Subscription:**

| Name | Type | Description |
| --- | --- | --- |
| **dateFrom** | *Date* | The start date of the subscription |
| **dateTo** | *Date* | The end date of the subscription |
| **isProcessing** | *Boolean* | Indicates whether there are ongoing changes for the subscription |
| **status** | *String* | The current status of the subscription |
| **subscriptions** | List of [*Product Subscriptions*](#product-subscription) | The list of product subscriptions |
| **subscriptionCredits** | List of [*Subscription Credits*](#subscription-credit) | The list of monthly inclusions/credits |
| **teamId** | *Date* | The account ID of the user |

<a name="product-subscription"></a>**Product Subscription:**

| Name | Type | Description |
| --- | --- | --- |
| **id** | *Long* | The id for the product subscription |
| **type** | *String* | The type of product subscription; Possible Values: `PHONE_NUMBER`, `OUTGOING_FAX` |
| **currentPlan** | [*Plan Subscription*](#plan-subscription) | The plan subscription you're currently subscribed to |
| **nextPlan** | [*Plan Subscription*](#plan-subscription) | The plan subscription to be subscribed to next period (Note: If a downgrade was made, the current and next plan subscriptions are different) |

<a name="plan-subscription"></a>**Plan Subscription:**

| Name | Type | Description |
| --- | --- | --- |
| **planId** | *Long* | The ID of the subscribed plan |
| **planName** | *String* | The name of the subscribed plan |
| **status** | *String* | The status of the plan subscription |
| **recurringFee** | *BigDecimal* | The recurring/monthly cost for the subscribed plan |
| **currency** | *Currency* | The currency for the recurring/monthly cost of the plan |

<a name="subscription-credit"></a>**Subscription Credits:**

| Name | Type | Description |
| --- | --- | --- |
| **teamId** | *Long* | The account ID of the user |
| **type** | *String* | The type of subscription credits that identifies where it can be used; Possible Values: `INCOMING_FAX_PAGES`, `OUTGOING_FAX_PAGES`, `PHONE_NUMBER_CREDITS`, `CURRENCY` |
| **amount** | *String* | The remaining amount of credits left for the subscription period |
| **currency** | *Currency* | The currency for the credits amount (Only valid for `CURRENCY` type) |

**Sample Response Body:**
```json
{  
   "teamId":5,
   "dateFrom":"2019-06-13T16:00:00.000Z",
   "dateTo":"2019-07-13T16:00:00.000Z",
   "status":"ACTIVE",
   "isProcessing":false,
   "subscriptionCredits":[  
      {  
         "teamId":5,
         "currency":null,
         "amount":13,
         "type":"INCOMING_FAX_PAGES",
         "_entityType":"SubscriptionCredits"
      },
      {  
         "teamId":5,
         "currency":null,
         "amount":3.0000000000,
         "type":"PHONE_NUMBER_CREDITS",
         "_entityType":"SubscriptionCredits"
      }
   ],
   "subscriptions":[  
      {  
         "id":10,
         "type":"PHONE_NUMBER",
         "currentPlan":{  
            "planId":5,
            "planName":"Sample Plan",
            "status":"ACTIVE",
            "recurringFee":0,
            "currency":"USD",
            "_entityType":"PlanSubscription"
         },
         "nextPlan":{  
            "planId":5,
            "planName":"Sample Plan",
            "status":"ACTIVE",
            "recurringFee":0,
            "currency":"USD",
            "_entityType":"PlanSubscription"
         },
         "_entityType":"ProductSubscription"
      },
      {  
         "id":4,
         "type":"OUTGOING_FAX",
         "currentPlan":{  
            "planId":3,
            "planName":"Sample Fax Plan",
            "status":"ACTIVE",
            "recurringFee":10.0000000000,
            "currency":"USD",
            "_entityType":"PlanSubscription"
         },
         "nextPlan":{  
            "planId":3,
            "planName":"Sample Fax Plan",
            "status":"ACTIVE",
            "recurringFee":10.0000000000,
            "currency":"USD",
            "_entityType":"PlanSubscription"
         },
         "_entityType":"ProductSubscription"
      }
   ],
   "_entityType":"Subscription"
}
```

## Subscribe to Fax Numbers
### Description
This is the core function for fax numbers. It allows you to subscribe to available fax numbers. Each subscription to a fax number has a monthly cost. If available, phone number credits may be used to pay for the fax numbers.

### Request
- URL: `/api/v1/number-subscription-request`
- Method: POST

**Request Body:**

| Name | Required | Type | Description |
| --- | :---: | --- | --- | 
| **productSubscriptionId** | **X** | *Long* | The account's product subscription ID for phone number (See [Show Subscription](#show-subscription)) |
| **numbers** | **X** | List of *Strings* | The list of numbers to subscribe to (See [Show Available Numbers](#show-available-numbers)) |

**Sample Request Body:**
```json
{  
   "productSubscriptionId":"10",
   "numbers":[  
      "61290000001"
   ]
}
```

### Response
- Status: `200 OK`
- Body: [Number Subscription Request Object](#number-subscription-request)


**Sample Response Body:**
```json
{  
   "id":4,
   "status":"PROCESSING",
   "numbers":[  
      {  
         "referenceId":"61290000001",
         "subscriptionId":10,
         "result":null,
         "error":null,
         "_entityType":"AddonSubscriptionAction"
      }
   ],
   "_entityType":"NumberSubscriptionUserRequest"
}
```

## Show Number Subscription Request
### Description
This function allows you to view the result of the fax number subscription request. Since subscription to the number is not synchronous, you can check the status and result of the request using this function.

### Request
- URL: `/api/v1/number-subscription-request/{numberSubscriptionRequestId}`
- Method: POST

**Request Parameters:**

| Name | Required | Type | Description |
| --- | :---: | --- | --- | 
| **numberSubscriptionRequestId** | **X** | *Long* | The ID of the number subscription request |

### Response
- Status: `200 OK`
- Body: [Number Subscription Request Object](#number-subscription-request)


**Sample Response Body:**
```json
Formatted JSON Data
{  
   "id":4,
   "status":"DONE",
   "numbers":[  
      {  
         "referenceId":"61290000001",
         "subscriptionId":10,
         "result":"SUCCESS",
         "error":null,
         "_entityType":"AddonSubscriptionAction"
      }
   ],
   "_entityType":"NumberSubscriptionUserRequest"
}
```

<a name="number-subscription-request"></a>**Number Subscription Request:**

| Name | Type | Description |
| --- | --- | --- |
| **id** | *Long* | The ID of the number subscription request |
| **status** | *String* | The status of the subscription to the fax number; Possible Values: `PROCESSING`, `DONE` |
| **numbers** | List of [*Addon Subscription Actions*](#addon-subscription-action) | The result for the subscription to the fax number |

<a name="addon-subscription-action"></a>**Addon Subscription Action:**

| Name | Type | Description |
| --- | --- | --- |
| **referenceId** | *String* | The fax number in the subscription request |
| **result** | *String* | The result of the subscription; Possible Values: `SUCCESS`, `FAIL` |
| **error** | *String* | The specific error for the subscription if the result is `FAIL` (See [below](#number-subscription-errors) for the list of possible errors) |
| **subscriptionId** | *Long* | The account's product subscription ID for phone number |

<a name="number-subscription-errors"></a>**Number Subscription Errors:**

| Error Name | Description |
| --- | --- |
| **NOT_FOUND** | The fax number is not valid |
| **FAILED_RESERVATION** | The fax number is not available anymore. Other users could have subscribed to the same number. |
| **RESERVATION_ERROR** | Other fax number/s included in the request is/are not available anymore. |
| **INSUFFICIENT_FUNDS** | The account doesn't have enough credits to purchase the number. |
| **CHARGING_ERROR** | There was a problem when trying to charge your account for the number. Try again or contact support if error still occurs. |
| **SERVICE_CONNECTION_ERROR** | There was a problem with the connection when trying to subscribe to the number. Try again or contact support if error still occurs. |

## Show All Subscribed Numbers
### Description
This function allows you to see the list of all the numbers subscribed for your account. A subscribed number may be active or inactive. A number is inactive if 1) the number has been unsubscribed or 2) account didn't have enough credits to renew the subscription for the number. 

If the number is inactive, you will not be able to view new faxes received for that number. The inactive number is still reserved for your account within 30 days after it's been deactivated. This means it's guaranteed that you could still resubscribe to the number within 30 days. After that, the number is unlinked from your account and may not be available anymore.

### Request
- URL: `/api/v1/number/team-number`
- Method: GET

**Request Parameters:**

| Name | Required | Type | Description |
| --- | :---: | --- | --- | 
| **offset** |  | *Integer* | The starting index for the records to be fetched; Must be greater than -1; Default: 0 |
| **max** |  | *Integer* | The maximum number of records to fetch; Must be greater than 0; Maximum: 100; Default: 100 |
| **status** |  | *String* | Filter for the status of the number; Possible Values: `ACTIVE`, `INACTIVE` |


### Response
- Status: `200 OK`
- Body: Paged Team Number

**Team Number:**

| Name | Type | Description |
| --- | --- | --- |
| **id** | *String* | The phone number |
| **teamId** | [*Phone Number Area*](#phone-number-area) | The area of the specific phone number |
| **teamId** | [*Phone Number Area*](#phone-number-area) | The area of the specific phone number |
| **teamId** | [*Phone Number Area*](#phone-number-area) | The area of the specific phone number |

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

## Unsubscribe Fax Numbers
### Description
This function allows you to view the result of the fax number subscription request. Since subscription to the number is not synchronous, you can check the status and result of the request using this function.

### Request
- URL: `/api/v1/number-subscription-request/{numberSubscriptionRequestId}`
- Method: POST

**Request Parameters:**

| Name | Required | Type | Description |
| --- | :---: | --- | --- | 
| **numberSubscriptionRequestId** | **X** | *Long* | The ID of the number subscription request |

### Response
- Status: `200 OK`
- Body: [Number Subscription Request Object](#number-subscription-request)


**Sample Response Body:**
```json
Formatted JSON Data
{  
   "id":4,
   "status":"DONE",
   "numbers":[  
      {  
         "referenceId":"61290000001",
         "subscriptionId":10,
         "result":"SUCCESS",
         "error":null,
         "_entityType":"AddonSubscriptionAction"
      }
   ],
   "_entityType":"NumberSubscriptionUserRequest"
}
```