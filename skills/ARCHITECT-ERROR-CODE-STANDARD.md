# Error Codes




##### Overview CommonBE Microservice response code   

| **Domain** | **Domain\_shortCode**T\_\<shortcode\>\_XXXXX | **Business Error** | **Technical Error** | **Reserve Code with below link** |
| --- | --- | --- | --- | --- |
| COMMON CODE / MIDDLEWARE / PROXYCACHE | `ALL`, `SDC`, `PRX` | 10000-16999 | 17000-19999 |  |
| CORE | `COR` | 20000-22999 | 27000-28999 | [\<\<not use move to \>\>Commonbe-\[authen, profile, core,profile-management\] - Error Codes](https://trueomx.atlassian.net/wiki/spaces/Universe/pages/3394830337/not+use+move+to+Commonbe-+authen+profile+core+profile-management+-+Error+Codes) |
| CAMPAIGN | `CPN` | 23000-26999 | 29000-29999 | [\<\<not use move to \>\>Commonbe-\[authen, profile, core,profile-management\] - Error Codes](https://trueomx.atlassian.net/wiki/spaces/Universe/pages/3394830337/not+use+move+to+Commonbe-+authen+profile+core+profile-management+-+Error+Codes) |
| TELCO/PACKAGE |  | 30000-36999 | 37000-39999 |  |
| NON-TELCO | `NTC` | 40000-46999 | 47000-49999 | [commonbe-nontel/commonbe-nontelco - Error Codes](https://trueomx.atlassian.net/wiki/spaces/Universe/pages/3611230209/commonbe-nontel+commonbe-nontelco+-+Error+Codes) |
| REWARD | `RWD` | 50000-56999 | 57000-59999 |  |
| PAYMENT | `PAY` | 60000-66999 | 67000-69999 | [Payment - Error Codes](https://trueomx.atlassian.net/wiki/spaces/Universe/pages/3675291662/Payment+-+Error+Codes) |
| PROFILE/AUTHEN | `PRF` `AUT` | 70000-76999 | 77000-79999 | [\<\<not use move to \>\>Commonbe-\[authen, profile, core,profile-management\] - Error Codes](https://trueomx.atlassian.net/wiki/spaces/Universe/pages/3394830337/not+use+move+to+Commonbe-+authen+profile+core+profile-management+-+Error+Codes) |
| PROMISE TO PAY | PTP | A0000-A6999 | A7000-A7999 |  |
| FEEDBACK | FBK | A8000-A9499 | A9500-A9999 |  |
| CMS |  | 80000-86999 | 87000-89999 |  |
| PARTNER |  | 90000-96999 | 97000-99999 |  |
|  |  |  |  |  |

#### **Default error handling per microservice**

| **Domain\_shortCode** |  | **Business Error** | **error Message** | **Technical Error** | **error Message** |
| --- | --- | --- | --- | --- | --- |
| PRF | SYSTEM | 75597 | External System Business error | 78597 | External System Technical error |
| AUT | SYSTEM | 75598 | External System Business error | 78598 | External System Technical error |
| PRM | SYSTEM | 76998 | External System Business error | 79998 | External System Technical error |
| COR | SYSTEM | 22998 | External System Business error | 28998 | External System Technical error |
| NTC | SYSTEM | 46998 | External System Business error | 49998 | External System Technical error |
