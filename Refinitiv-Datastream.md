<html>
<body>
<!--StartFragment--><p style="margin: 0px; padding: 0px; color: rgb(51, 51, 51); font-family: Arial, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"> </p><h2 style="margin: 30px 0px 0px; padding: 0px; color: rgb(51, 51, 51); font-size: 1.43em; font-weight: normal; line-height: 1.2; text-transform: none; font-family: Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>데이터 개요</strong></h2>

  |   | Description
-- | -- | --
Category | Equities / Economics / Equity indices / Credit Default Swaps / Commodities / Exchange Rates / Interest Rates / Bond Indices |  
Sub-Category | Periodical |  
Frequency | Periodical (depends on data) |  
Coverage | Global |  
Vendor | Refinitiv |  
Item | Refinitiv Datastream |  
Usage | back-testing / |  
Period | All Period |  
Status | 적재 | 검토/구매/수신,적재/통합

<p style="margin: 10px 0px 0px; padding: 0px; color: rgb(51, 51, 51); font-family: Arial, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"> </p><!--EndFragment-->
</body>
</html>데이터 개요
Description

Category

Equities / Economics / Equity indices / Credit Default Swaps / Commodities / Exchange Rates / Interest Rates / Bond Indices

Sub-Category

Periodical

Frequency

Periodical (depends on data)

Coverage

Global

Vendor

Refinitiv

Item

Refinitiv Datastream

Usage

back-testing /

Period

All Period

Status

적재

검토/구매/수신,적재/통합

Refinitiv 에서 제공하는 데이터 서비스로, 개별 주가 정보, ETF 가격 정보, 지수 및 매크로 등의 다양한 정보를 제공 받을 수 있으며, 제공되는 데이터는 다음과 같다.

Equities

Economics

Equity indices

Credit Default Swaps

Commodities

Exchange Rates

Interest Rates

Bond Indices

단, 서비스 내에서 검색 되는 모든 데이터가 조회 가능한 것은 아니며, 일부 데이터의 경우 라이센스 이슈 또는 추가 구독이 필요하다 (Ex. 블룸버그 index 데이터)

사용하고자 하는 종목의 정보는 아래의 페이지에서 확인 가능하다. 텍스트로 검색하거나 좌상단의 Explore 탭을 통해 원하는 종류의 데이터 SYMBOL을 확인 (Symbol = TICKER)

http://product.datastream.com/dsws/1.0/DSLogon.aspx?AppGroup=DSAddin&env=PROD&persisttoken=true&redirect=http%3a%2f%2fproduct.datastream.com%2fnavigator%2fSearch.aspx%3fAppGroup%3dDSAddin&srcapp=fast&srcappver=4.7.131.5712

The Hitchhiker's Guide to the QRAFT > Refinitiv Datastream > image-20220922-003839.png
The Hitchhiker's Guide to the QRAFT > Refinitiv Datastream > image-20220922-003820.png

*(계정 안내가 필요하면 데이터팀으로 문의)

사용 방법
Snowflake
Datastream 데이터는 Snowflake 를 통해 접근 가능하며, 사용 방법은 아래의 두 가지 방법으로 나뉜다.

* Refinitiv QA
-Datastream의 모든 데이터는 Snowflake 상의 Refinitiv QA를 통해서도 제공된다.

-QA 데이터베이스의 [DS2]로 시작하는 테이블들로 구성된다.

Location

QA.DBO.DS2***

Platform

Snowflake

[[Snowflake] Snowflake User Manual](https://qraftec.atlassian.net/wiki/spaces/QW/pages/232391356)

-Refinitv QA를 통해 제공되는 테이블 리스트 및 데이터 정보



* Batch Table
Refinitiv QA와 별개로, 요청에 따라 개별적으로 적재 중인 Datastream 데이터는 아래의 Snowflake의 아래 테이블에 적재된다.

Location

Snowflake

TICKER : DATASTREAM.PUBLIC.DS_TICKER

DATA : DATASTREAM.PUBLIC.DS_DATA

Platform

Snowflake

[[Snowflake] Snowflake User Manual](https://qraftec.atlassian.net/wiki/spaces/QW/pages/232391356)

Schema

DS_TICKER

DS_DATA

DS_TICKER

COLUMN

DATA TYPE

티커

TICKER

VARCHAR

필드

FILED

VARCHAR

데이터명

NAME

VARCHAR

데이터명(전체)

FULL_NAME

VARCHAR

추가일

CREATED_AT

TIMESTAMP

DS_DATA

COLUMN

DATA TYPE

티커

TICKER

VARCHAR

코드

CODE

VARCHAR

필드

FIELD

VARCHAR

일자

CALENDAR_DATE

DATE

값

VALUE

FLOAT

Ticker 추가 요청 방법

현재 적재되고 있는 데이터 목록은 티커 테이블에서 확인하실 수 있습니다. 원하시는 데이터가 현재 적재 중이 아닐 경우, 데이터팀으로 아래의 정보와 함께 ticker 추가 요청을 보내주시면 됩니다.

-Datastream Ticker

-Datastream Field

티커 적재 이후 데이터는 다음 자정 시점부터 적재됩니다. 즉시 적재가 필요한 경우 따로 고지 부탁드립니다.

Unpadded Data

Datastream의 데이터는 Ticker-Field 정보를 토대로 호출됩니다. 데이터가 존재하지 않는 일자에 대해 기본적으로 left-padding을 수행합니다. 따라서 보다 정확한 데이터의 적재를 위해, 아래의 Field 에 대해서는 #S 옵션을 통해 unpadded 데이터를 적재합니다.

PI / RI / RY / ER → PI#S / RI#S / RY#S / ER#S

아래의 Ticker는 항상 실제값만이 return되며, 따라서 unpadded 옵션이 존재하지 않으므로 Field 값을 그대로 이용합니다.

ESA / TR

일부 데이터의 경우, 필드를 지원하지 않습니다. 이 경우 필드 값을 생략하거나 ‘x' 를 입력하여 Default 데이터를 받을 수 있다. DB 상에서는 API 포맷의 일관성을 유지하기 위해 'x’ 를 입력하여 DS_TICKER 테이블에 적재한다.

(구 포맷)

Refinitiv Datastream 서비스를 통해 받을 수 있는 US Macro 데이터

Description

Notes

Name

US Macro

Period

All Period

Frequency

Periodical

Historical/Realtime

Historical

Source

Refinitiv Datastream

SOAP Server Protocol

Status

통합

검토/구매/수신,적재/통합

Location

Kirin API (Aqueduct 전환 예정)

1. Data Location
Refinitiv Datastream SOAP Server

Refinitiv SOAP서버가 설치된 PC를 통해 client request를 전송

Snowflake

요청한 티커에 대해 daily batch 를 통해 Snowflake 테이블에 적재

2. Schema
DS_TICKER

티커

TICKER

VARCHAR

필드

FILED

VARCHAR

데이터명

NAME

VARCHAR

데이터명(전체)

FULL_NAME

VARCHAR

추가일

CREATED_AT

TIMESTAMP

DS_DATA