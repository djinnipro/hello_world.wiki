# Kolibri RESTful API Manual

- [Kolibri RESTful API Manual](#kolibri-restful-api-manual)
  - [Overview](#overview)
    - [FILTERS](#filters)
    - [SORTING](#sorting)
    - [PAGINATION](#pagination)
    - [PROJECTIONS](#projections)
    - [EMBEDDED RESOURCES](#embedded-resources)
    - [HATEOAS](#hateoas)
    - [HTTP Status Codes](#http-status-codes)
  - [Main fields](#main-fields)
  - [System constants](#constants)
    - [UserType](#usertype)
    - [Role](#role)
    - [Anthropometric data](#anthropometric-data)
      - [Gender](#gender)
      - [Race](#race)
      - [BloodType](#bloodtype)
      - [BloodRhFactor](#bloodrhfactor)
      - [WeightUnits](#weightunits)
      - [HeightUnits](#heightunits)
    - [Measurements data](#measurements-data)
      - [TestUnits](#testunits)
      - [CategoryTypes](#categorytypes)
      - [DiseasesType](#diseasestype)
      - [DesiaseMethods](#desiasemethods)
    - [Finance data](#finance-data)
      - [UserTarificationPlanAction](#usertarificationplanaction)
  - [App Authentification](#app-authentification)
  - [REST Resource](#rest-resource)
    - [User account](#user-account)
      - [Registration](#registration)
      - [Account Verification](#account-verification)
      - [Authentification](#authentification)
      - [Password reset](#password-reset)
      - [Forgetme](#forgetme)
      - [Change email](#change-email)
      - [Pending verification](#pending-verification)
    - [User](#user)
      - [Read User](#read-user)
      - [Update User](#update-user)
    - [Profile](#profile)
      - [Read Profile](#read-profile)
      - [Update Profile](#update-profile)
    - [System settings](#system-settings)
      - [Read System settings](#read-system-settings)
      - [Update System settings](#update-system-settings)
    - [Email notification preference](#email-notification-preference)
      - [Read Email notification preference](#read-email-notification-preference)
      - [Update Email notification preference](#update-email-notification-preference)
    - [Additional information](#additional-information)
      - [Read Additional Information](#read-additional-information)
      - [Update additional information](#update-additional-information)
      - [Create additional information](#create-additional-information)
    - [Finance](#finance)
      - [Invoice](#invoice)
        - [Read invoice](#read-invoice)
        - [Create invoice](#create-invoice)
        - [Update invoice](#update-invoice)
        - [Delete invoice](#delete-invoice)
        - [Read invoices collection](#read-invoices-collection)
        - [Generate PDF invoice](#generate-pdf-invoice)
        - [Send invoice via email](#send-invoice-via-email)
        - [Pay invoice](#pay-invoice)
        - [Solve invoice](#solve-invoice)
      - [Transaction](#transaction)
        - [Read transaction](#read-transaction)
        - [Read transaction collection](#read-transaction-collection)
      - [User Balance History](#user-balance-history)
        - [Read User Balance History collection](#read-user-balance-history-collection)
    - [Plans](#plans)
      - [Plan Settings](#plan-settings)
        - [Read User Tarification Plan](#read-user-tarification-plan)
        - [Update User Tarification Plan](#update-user-tarification-plan)
      - [Order Plan](#order-plan)
        - [Read Order Plan](#read-order-plan)
        - [Create Order Plan](#create-order-plan)
      - [Sales](#sales)
        - [Read sales](#read-sales)
        - [Read sales collection](#read-sales-collection)
      - [Tarification Zone](#tarification-zone)
        - [Read Tarification Zone](#read-tarification-zone)
        - [Read Tarification Zone collection](#read-tarification-zone-collection)
    - [Tests](#tests)
      - [Read Test](#read-test)
      - [Update Test](#update-test)
      - [Read test collection](#read-test-collection)
      - [Read latest test](#read-latest-test)
      - [Read ECG](#read-ecg)
      - [Read Dynamic Parameters](#read-dynamic-parameters)
      - [Generate PDF Test](#generate-pdf-test)
      - [Dynamic Parameters print](#dynamic-parameters-print)
      - [Send Dynamic Parameters via email](#send-dynamic-parameters-via-email)
      - [Send test via email](#send-test-via-email)
      - [Test available parameters](#test-available-parameters)
      - [Upload measurements to DB](#upload-measurements-to-db)
      - [Upload measurements from mobile App](#upload-measurements-from-mobile-app)
    - [Remote Doctor](#remote-doctor)
      - [Read Remote Doctor](#read-remote-doctor)
      - [Delete Remote Doctor](#delete-remote-doctor)
      - [Reject Remote Doctor](#reject-remote-doctor)
      - [Approve Remote Doctor](#approve-remote-doctor)
      - [Generate QR-code](#generate-qr-code)
    - [Remote Patients](#remote-patients)
      - [Read remote patients](#read-remote-patients)
      - [Update Remote patient](#update-remote-patient)
      - [Subscribe remote patient](#subscribe-remote-patient)
      - [Delete remote patient](#delete-remote-patient)
      - [Approve QR-code](#approve-qr-code)
    - [Self Patients](#self-patients)
      - [Read Self Patient](#read-self-patient)
      - [Read Self Patients Collections](#read-self-patients-collections)
      - [Create Self Patients](#create-self-patients)
      - [Update Self Patients](#update-self-patients)
      - [Delete Self Patients](#delete-self-patients)
    - [Medical Staff](#medical-staff)
      - [Read Medical Staff](#read-medical-staff)
      - [Read Medical Staff Collection](#read-medical-staff-collection)
      - [Create Medical Staff](#create-medical-staff)
      - [Update Medical Staff](#update-medical-staff)
      - [Medical Staff Permission](#medical-staff-permission)
      - [Delete Medical Staff](#delete-medical-staff)
    - [Staff](#staff)
      - [Staff Profile](#staff-profile)
      - [Update Staff profile](#update-staff-profile)
    - [SSE Notification](#sse-notification)
---

## Overview

В примерах для API endpoints используется утилита командной строки [HTTPie](#https://httpie.org)

---

Дополнительные возможности при обращении к API endpoints

### FILTERS

> MONGO FILTERS

?where={“lastname”: “Doe”}

or

> PYTHON FILTERS

?where=lastname==“Doe”

### SORTING

> SORT BY ‘TOTAL’, DESCENDING

> MONGO STYLE

?sort=[(“total”: -1)]

or

> PYTHON STYLE

?sort=-total

### PAGINATION

> MAX 20 RESULTS/PAGE; PAGE 2

?max_results=20&page=2

### PROJECTIONS

> RETURN ALL FIELDS BUT ‘AVATAR’

?projection={"avatar": 0}

> ONLY RETURN ‘LASTNAME’

?projection={"lastname": 1}

### EMBEDDED RESOURCES

?embedded={"author": 1}

> NOT EMBEDDED

author = 1, 1 = id

``` bash
$ curl -i <url>

HTTP/1.1 200 OK
{
    "title": "Book Title",
    "description": "book description",
    "author": 1
}
```

> EMBEDDED

author = Object

> REQUEST EMBEDDED AUTHOR

``` bash
$ curl -i <url>?embedded={"author": 1}
HTTP/1.1 200 OK
{
    "title": "Book Title",
    "description": "book description",
    "author": {
        "firstname": "Mark",
        "lastname": "Green",
    }
}
```

### HATEOAS

Объекты `next` и `last` используются в пагинации.

`next` -> `href` - следующая страница результатов

`last` -> `href` - последняя страница результатов

``` json
{
    "_links": {
        "self": {
            "href": "/people",
            "title": "people"
        },
        "parent": {
            "href": "/",
            "title": "home"
        },
        "next": {
            "href": "/people?page=2",
            "title": "next page"
        },
        "last": {
            "href": "/people?page=10",
            "title": "last page"
        }
    }
}
```

### HTTP Status Codes

[REST API Tutorial](https://restfulapi.net/http-status-codes)

[HTTP Status Codes](https://www.restapitutorial.com/httpstatuscodes.html)

Samples

|**HTTP Code**| **Status**           |**HTTP response message**| **Description**                                                                     |
|:-----------:|:---------------------|:------------------------|:------------------------------------------------------------------------------------|
|    *200*    | `Ok`                 | JSON Object             | Данные получены                                                                     |
|    *201*    | `Created`            |                         | Пользователь создан                                                                 |
|    *400*    | `BadRequest`         | Payload format error    | Неверный формат данных                                                              |
|    *401*    | `Unauthorized`       | Allready activated      | Пользователь не авторизирован                                                       |
|    *401*    | `Unauthorized`       | User is locked          | Пользователь зблокирован                                                            |
|    *404*    | `NotFound`           |                         | Ссылка смены пароля не действительна                                                |
|    *406*    | `NotAcceptable`      |                         | Формат запроса правильный но сервер не смог правилльно его обработать               |
|    *409*    | `Conflict`           | Username already exists | Пользователь с таким именем уже есть                                                |
|    *422*    | `UnprocessableEntity`|                         | Неверный формат                                                                     |
|    *500*    | `InternalServerError`|                         | Ошибка сервера                                                                      |

[Menu](#kolibri-restful-api-manual)

---

## Main fields

| **Fields**        |   **Type**   |       **Description**                           |
|-------------------|:------------:|:------------------------------------------------|
|*user_id*          |    number    | Идентификатор пользователя системы              |
|*patient_id*       |    number    | Идентификатор профиля пользователя или пациента |
|*staff_id*         |    number    | Идентификатор медицинского персонала            |
|*remote_patient_id*|    number    | Идентификатор удаленного пациента               |

**user_id** - Данный параметр приходит в теле ответа метода [/api/login](#authentification), а так же это поле `_id` модели [User](#read-user)

**patient_id** - Данный параметр приходит в теле ответа модели [Patient](#read-self-patient) и соответствует полю `_id`.
В случае личного Profile данный параметр приходит в теле ответа модели [User](#read-user) и соответствует полю `_self_patient`.

**staff_id** - Данный параметр приходит в теле ответа модели [MedicalStaff](#read-medical-staff) и соответствует полю `_id`.

**remote_patient_id** - Данный параметр приходит в теле ответа модели [RemotePatient](#read-remote-patient) и соответствует полю `_id`.

[Menu](#kolibri-restful-api-manual)

---

<!-- System constants -->

## System constants

### UserType

Field: `user_type`

The various user types

|   **Enums**    |**Code**|     **Description**                         |
|----------------|:------:|:--------------------------------------------|
| *indefined*    |    0   | Registered user with indefined type of plan |
| *system*       |    1   | System account                              |
| *personal*     |    2   | Account with the personal plan              |
| *corporate*    |    3   | Account with the corporate plan             |
| *medicalstaff* |    4   | Account with Medical Staff plan             |

[Menu](#kolibri-restful-api-manual)

---

### Role

Field: `role`

The various user roles

|   **Enums**    |**Code**|     **Description**                                              |
|----------------|:------:|:-----------------------------------------------------------------|
| *locked*       | 0      | Access to protected resources denied                             |
| *unlocked*     | 1      | Access is allowed to resources without buying a plan             |
| *activated*    | 2      | Access allowed to resources according to plan type               |
| *staff*        | 3      | Access allowed to resources according to Medical Staff plan type |
| *deactivated*  | 4      | Access denied                                                    |
| *root*         | 1000   | Access granted                                                   |

[Menu](#kolibri-restful-api-manual)

---

### Anthropometric data

#### Gender

Field: `gender`

The various user genders

|   **Enums**    |**Code**| **Description** |
|----------------|:------:|:----------------|
| *male*         | 0      | Male            |
| *female*       | 1      | Female          |

[Menu](#kolibri-restful-api-manual)

---

#### Race

Field: `race`

The various user races

|   **Enums**    |**Code**| **Description** |
|----------------|:------:|:----------------|
| *light*        | 0      | Light-skin      |
| *asian*        | 1      | Asian           |
| *dark*         | 2      | Dark-skin       |

[Menu](#kolibri-restful-api-manual)

---

#### BloodType

Field: `blood_type`

The various user blood types

|   **Enums**    |**Code**| **Description**     |
|----------------|:------:|:--------------------|
| *O*            | 1      | O(I)                |
| *A*            | 2      | A(II)               |
| *B*            | 3      | B(III)              |
| *AB*           | 4      | AB(IV)              |
| *UNKNOWN*      | 5      | Unknown             |

**Default** - *UNKNOWN*

[Menu](#kolibri-restful-api-manual)

---

#### BloodRhFactor

Field: `rh_factor`

The various user Blood Rh Factors

|   **Enums**    |**Code**| **Description**     |
|----------------|:------:|:--------------------|
| *negative*     | 0      | RH.NEGATIVE         |
| *positive*     | 1      | RH.POSITIVE         |
| *unknown*      | 2      | Unknown             |

**Default** - *unknown*

[Menu](#kolibri-restful-api-manual)

---

#### WeightUnits

Field: `weight_unit`

The various user Weight Units

|   **Enums**    |**Code**| **Description** |
|----------------|:------:|:----------------|
| *kg*           | 0      | Killograms      |
| *lb*           | 1      | Libra           |

**Default** - *kg*

[Menu](#kolibri-restful-api-manual)

---

#### HeightUnits

Field: `height_unit`

The various user Height Units

|   **Enums**    |**Code**| **Description** |
|----------------|:------:|:----------------|
| *cm*           | 0      | Centimeter      |
| *ft*           | 1      | Foot            |

**Default** - *cm*

[Menu](#kolibri-restful-api-manual)

---

### Measurements data

#### TestUnits

Field: `TestUnits`

The various Test Units

|   **Enums**    |**Code**| **Description** |
|----------------|:------:|:----------------|
| *none*         | 0      | Unknown         |
| *mmol*         | 1      | m/mol           |
| *mg*           | 2      | mg              |

**Default** - *mmol*

[Menu](#kolibri-restful-api-manual)

#### CategoryTypes

Field: `CategoryTypes`

The various Category Types

|   **Enums**    |**Code**| **Description**         |
|----------------|:------:|:------------------------|
| *system*       | 0      | System Category         |
| *param*        | 1      | Parametrs Category      |
| *findings*     | 2      | Findings Category       |
| *diseases*     | 3      | Diseases Category       |

[Menu](#kolibri-restful-api-manual)

---

#### DiseasesType

Field: `DiseasesType`

The various Diseases Types

|   **Enums**    |**Code**| **Description**         |
|----------------|:------:|:------------------------|
| *findings*     | 0      | Findings                |
| *diseases*     | 1      | Diseases                |

[Menu](#kolibri-restful-api-manual)

---

#### DesiaseMethods

Field: `DesiaseMethods`

The various Desiases Methods

|   **Enums**    |**Code**| **Description**                                                                                |
|----------------|:------:|:-----------------------------------------------------------------------------------------------|
| *nomethod*     | 0      | No method                                                                                      |
| *mc*           | 1      | Simplified Minnesota Code                                                                      |
| *nc*           | 2      | Simplified Novacode Code                                                                       |
| *icd10*        | 3      | International Statistical Classification of Diseases and Related Health Problems 10th Revision |

[Menu](#kolibri-restful-api-manual)

---

### Finance data

#### UserTarificationPlanAction

Field: `UserTarificationPlanAction`

The various UserTarificationPlanAction

|   **Enums**             |**Code**| **Description**        |
|-------------------------|:------:|:-----------------------|
| *activate*              | 0      | Activation Paln by key |
| *renewal*               | 1      | Renewal Plan           |
| *buy*                   | 2      | Buy new Plan           |
| *balance_replenishment* | 3      | Balance replenishment  |

[Menu](#kolibri-restful-api-manual)

---

<!-- Authentification -->

## App Authentification

Access Key Authentication

RESTful API не имеет соостояния, поэтому при каждом запросе к endpoint api в Headers необходимо добавлять следующие поле

Header: Authorization: Bearer [token]

**token** - Данный параметр приходит в теле ответа метода [/api/login](#authentification) и соответствует полю `token`

Sample

> authorization: **Bearer** eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0

[Menu](#kolibri-restful-api-manual)

---

<!-- REST Resource -->

## REST Resource

### User account

Набор API endpoints для регистрации, верификации аккаунта, аутентификации, сброся пароля, подтверждения сброся пароля,
удаления аккаунта пользователя, подтверждения удаления аккаунта пользователя, подтверждения смены Email пользователя.

Methods:

|                **API Name**                                   |**HTTP Method**|      **Description**                   |
| --------------------------------------------------------------|:-------------:|:---------------------------------------|
| [/api/register](#registration)                                |      POST     | Register User account                  |
| [/api/unlock/[string:unlock_key]](#account-verification)      |      GET      | User Account Verification              |
| [/api/login](#authentification)                               |      POST     | User Authentification                  |
| [/api/password-reset](#password-reset)                        |      POST     | User password reset                    |
| [/api/password-reset/[string:reset_key]](#password-reset)     |      POST     | Confirm User password reset            |
| [/api/forgetme](#forgetme)                                    |      POST     | Deleting user                          |
| [/api/forgetme/[string:forgetme_key]](#forgetme)              |      POST     | Confirm user deleting                  |
| [/api/check/email-change/[string:unlock_key]](#change-email)  |      GET      | Confirm change email                   |
| [/api/email/pending-verification](#pending-verification)      |      GET      | Send an email with a confirmation link |

[Menu](#kolibri-restful-api-manual)

---

<!-- Registration -->

#### Registration

Регистрация пользователя системы.

**Method**: `/api/register`

HTTP request

> **POST** /api/register

Request body

> JSON representation

``` json
{
    "fullname": "Test User",
    "password": "password",
    "username": "lgax@mailed.ro"
}
```

Fields:

|   **Field**    |   **Type**   |**Right**|  **Description**     |
|----------------|:------------:|:-------:|:---------------------|
|   *username*   |    string    |W        | Unique user email    |
|   *password*   |    string    |W        | User password        |
|   *fullname*   |    string    |W        | User full name       |

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_status": "OK",
    "message": "success"
}
```

Fields:

|   **Field**    |   **Type**   |     **Description**     |
|----------------|:------------:|:------------------------|
|   *_status*    |    string    |    Resource status      |
|   *message*    |    string    |    Resource message     |

Authorization Scopes:

> Does not require authorization

Sample

``` bash
http -v POST https://kolibri.one/api/register ^
fullname="Test User" ^
username="lgax@mailed.ro" ^
password="password"
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Account Verification -->

#### Account Verification

Верификация аккаунта пользователя системы.

**Method**: `/api/unlock/<string:unlock_key>`

Query parameters:

| **Parameters** |   **Type**   |       **Description**        |
|----------------|:------------:|:-----------------------------|
|  *unlock_key*  |    string    | Token received in the message|

HTTP request

> **GET** /api/unlock/IYJKdEGCLIjdABZbOWVgtHBIHGrxXzfxfc7Fin94wjtro6h6OPqGcAgHwF4MN8JwigPINJQRW8tuQFLhySUsfVJy1sFQ78V86hD3hqzzvbTrLyQ2Gtu24536YCao0DIm

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_status": "OK",
    "message": "unlock user"
}
```

Fields:

|   **Field**    |   **Type**   |     **Description**     |
|----------------|:------------:|:------------------------|
|   *_status*    |    string    |    Resource status      |
|   *message*    |    string    |    Resource message     |

Authorization Scopes:

> Does not require authorization

Sample

``` bash
http -v GET https://kolibri.one/api/unlock/rMrqqI4IEPHoKmAbgxoDirv5cLKFfRzc6hWPBGq16mQ6BUpkaZK6jhzJXCqtFoTuoZn95aS9f1MwKWwZDIUY8FC9PburdWtns37ARpvZ0BTe7R7h0JT
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Authentification -->

#### Authentification

Аутентификация пользователя системы.

**Method**: `/api/login`

HTTP request

> **POST** /api/login

Request body

> JSON representation

``` json
{
    "username": "lgax@mailed.ro",
    "password": "password"
}
```

Fields:

|   **Field**    |   **Type**   |**Right**| **Description**     |
|----------------|:------------:|:-------:|:--------------------|
|   *username*   |    string    |W        | Unique user email   |
|   *password*   |    string    |W        | User password       |

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_etag": "500c3e786eaf4eddd1c0986717520cf482395ba0",
    "_status": "OK",
    "token": "eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0.0mJms9nHw6CLq9qgZrin_qEJLeYrx4-Lpu8NKL7S510",
    "user_id": 14,
    "user_type": 0
}
```

Fields:

|   **Field**              |**Type**|**Right**|     **Description**                              |
|--------------------------|:------:|:-------:|:-------------------------------------------------|
| *_etag*                  |string  |R        | ETag or entity tag                               |
| *_status*                |string  |R        | Resource status                                  |
| *token*                  |string  |R        | Security token for access to protected resources |
| *user_id*                |number  |R        | The unique identifier of the user in the system  |
| [*user_type*](#usertype) |number  |R        | Type of user in the system                       |

Authorization Scopes:

> Does not require authorization

Sample

``` bash
http -v POST https://kolibri.one/api/login ^
username="lgax@mailed.ro" ^
password="password"
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Password reset -->

#### Password reset

Сброс пароля пользователя системы.

##### 1'st STAGE

**Method**: `/api/password-reset`

HTTP request

> **POST** /api/password-reset

Request body

>JSON representation

``` json
{
    "username": "lgax@mailed.ro"
}
```

Fields:

|**Field** |**Type**|**Right**|**Description**     |
|----------|:------:|:-------:|:-------------------|
|*username*|string  |W        |Unique user email   |

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_status": "OK",
    "message": "success"
}
```

Fields:

|   **Field**    |   **Type**   |     **Description**     |
|----------------|:------------:|:------------------------|
|   *_status*    |    string    |    Resource status      |
|   *message*    |    string    |    Resource message     |

Authorization Scopes:

> Does not require authorization

Sample

``` bash
http -v POST https://kolibri.one/api/password-reset ^
username="lgax@mailed.ro"
```

##### 2'nd STAGE

**Method**: `/api/password-reset/<string:reset_key>`

Query parameters:

| **Parameters** |   **Type**   |       **Description**         |
|----------------|:------------:|:------------------------------|
|  *reset_key*   |    string    | Token received in the message |

HTTP request

> **POST** /api/password-reset/3DAoq4X3K1JWupGyaT1EmZ8NmbOXwmoIN1gNyCOFaGsk1pBnodghtJR6J

Request body

>JSON representation

``` json
{
    "password": "password"
}
```

Fields:

|   **Field**    |   **Type**   |**Right**|     **Description**     |
|----------------|:------------:|:-------:|:------------------------|
|   *password*   |    string    |W        |    New user password    |

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_status": "OK",
    "message": "success"
}
```

Fields:

|   **Field**    |   **Type**   |     **Description**     |
|----------------|:------------:|:------------------------|
|   *_status*    |    string    |    Resource status      |
|   *message*    |    string    |    Resource message     |

Authorization Scopes:

> Does not require authorization

Sample

``` bash
http -v POST https://kolibri.one/api/password-reset/3DAoq4X3K1JWupGyaT1EmZ8NmbOXwmoIN1gNyCOFaGsk1pBnodghtJR6JfPRH0TX ^
password="password"
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Forgetme -->

#### Forgetme

Удаление пользователя системы.

##### 1 STAGE

**Method**: `/api/forgetme`

HTTP request:

> **POST** /api/forgetme

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_status": "OK",
    "message": "success"
}
```

Fields:

|   **Field**    |   **Type**   |     **Description**     |
|----------------|:------------:|:------------------------|
|   *_status*    |    string    |    Resource status      |
|   *message*    |    string    |    Resource message     |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v POST https://kolibri.one/api/forgetme ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

##### 2 STAGE

**Method**: `/api/password-reset/<string:forgetme_key>`

Query parameters:

| **Parameters** |   **Type**   |       **Description**         |
|----------------|:------------:|:------------------------------|
| *forgetme_key* |    string    | Token received in the message |

HTTP request:

> **POST** /api/forgetme/2w1dTcIbjz27omLwTnPum1LKJ0WbipgFOeasGrqZjKLqxUh29ZrWJUPPQEnocHHdZKaBxs1EpvPKlyEx544uKIyh

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_status": "OK",
    "message": "success"
}
```

Fields:

|   **Field**    |   **Type**   |     **Description**     |
|----------------|:------------:|:------------------------|
|   *_status*    |    string    |    Resource status      |
|   *message*    |    string    |    Resource message     |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v POST https://kolibri.one/api/forgetme/2w1dTcIbjz27omLwTnPum1LKJ0WbipgFOeasGrqZjKLqxUh29ZrWJUPPQEnocHHdZKaBxs1EpvPKlyEx544uKIyh15wap83fLJY78TXf1FB87ul3hwCO ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ"
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Change email -->

#### Change email

Подтверждение изменения Email пользователя системы.

**Method**: `/api/check/email-change/<string:unlock_key>`

HTTP request

> **GET** /api/check/email-change/IYJKdEGCLIjdABZbOWVgtHBIHGrxXzfxfc7Fin94wjtro6h6OPqGcAgHwF4MN8JwigPINJQRW8tuQFLhySUsfVJy1sFQ78V86hD3hqzzvbTrLyQ2Gtu24536YCao0DIm

Request body

> The request body must be empty.

Query parameters:

| **Parameters** |   **Type**   |       **Description**        |
|----------------|:------------:|:-----------------------------|
|  *unlock_key*  |    string    | Token received in the message|

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_status": "OK",
    "token": "eyJpYXQiOjE1NDAyMjEzMzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzU3MzMwfQ.eyJsb2dpbiI6InZtYXhAby5zcGFtdHJhcC5ybyJ9.fCEyNLxD1I30ryCjIjD_m2M_bGd_5TNd8Pzb-gIb1OQ"
}
```

Fields:

|   **Field**    |   **Type**   |     **Description**     |
|----------------|:------------:|:------------------------|
|   *_status*    |    string    | Resource status         |
|   *token*      |    string    | New security token      |

Authorization Scopes:

> Does not require authorization

Sample

``` bash
http -v  GET https://kolibri.one/api/check/email-change/Mzkshq0cXFPVAvNmd2PdbmcwoQNVrdbJ9q2ysk5va31nj4QGg80AB1i96l52UmMIK7jckyM4meFsmhXty0aoNuZlzSpJzJ
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Pending verification -->

#### Pending verification

Повторное отправление письма для изменения Email пользователя системы.

**Method**: `/api/email/pending-verification`

HTTP request

> **GET** /api/email/pending-verification

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_status": "OK"
}
```

Fields:

|   **Field**    |   **Type**   |     **Description**     |
|----------------|:------------:|:------------------------|
|   *_status*    |    string    | Resource status         |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/email/pending-verification ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

### User

Набор API endpoints для манипуляции над аккаунтом пользователя системы.

Methods:

|                **API Name**                                   |**HTTP Method**|      **Description**          |
| --------------------------------------------------------------|:-------------:|:------------------------------|
| [/api/user/[user_id]](#user-get)                              | GET           | get user data                 |
| [/api/user/[user_id]](#user-patch)                            | PATCH         | patch user data               |

[Menu](#kolibri-restful-api-manual)

---

#### Read User

Получение данных аккаунта пользователя системы.

**Method**: `/api/user/[user_id]`

HTTP request

> **GET** /api/user/14

Query parameters

| **Parameters** |   **Type**   |       **Description**                           |
|----------------|:------------:|:------------------------------------------------|
|  *user_id*     |    number    | The unique identifier of the user in the system |

**user_id** - Данный параметр приходит в теле ответа метода [/api/login](#authentification)

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-22 10:05:48",
    "_deleted": false,
    "_etag": "500c3e786eaf4eddd1c0986717520cf482395ba0",
    "_id": 16,
    "_links": {
        "collection": {
            "href": "user",
            "title": "user"
        },
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "user/16",
            "title": "User"
        }
    },
    "_self_patient": 22,
    "_updated": "2018-10-22 10:49:46",
    "activated": false,
    "balance": 2000.0,
    "block": false,
    "bonus_measurement": 0,
    "bonus_patient": 0,
    "bonus_staff": 0,
    "exist_patient": 0,
    "exist_staff": 0,
    "failed_tests": 0,
    "free_patients": 0,
    "free_patients_left": 0,
    "free_staff": 0,
    "free_staff_left": 0,
    "free_tests": 0,
    "free_tests_left": 0,
    "full_name": "Test User",
    "login_email": "lgax@mailed.ro",
    "sex": null,
    "successful_test": 0,
    "unpaid_invoice": 0,
    "unviewed_measurements": 0,
    "user_type": 0
}
```

Fields:

|   **Field**             |**Type**|**Right**|     **Description**                                                                                        |
|-------------------------|:------:|:-------:|:-----------------------------------------------------------------------------------------------------------|
| *_created*              |string  |R        |Дата создания записи                                                                                        |
| *_deleted*              |bool    |R        |Soft delete                                                                                                 |
| *_etag*                 |string  |R        |ETag or entity tag                                                                                          |
| [*_id*](#main-fields)   |number  |R        |Уникальный идентификатор пользователя                                                                       |
| *_self_patient*         |number  |R        |Уникальный идентификатор Profile id                                                                         |
| *_updated*              |string  |R        |Дата последнего обновления записи                                                                           |
| *activated*             |bool    |R        |Статус автивации, зависит от наличия плана                                                                  |
| *balance*               |float   |R        |Значение виртуального баланса в системе                                                                     |
| *block*                 |bool    |R        |Статус блокировки                                                                                           |
| *bonus_measurement*     |number  |R        |Количество бонусных измерений                                                                               |
| *bonus_patient*         |number  |R        |Количество бонусных пациентов, актуально для Corporate Plan                                                 |
| *bonus_staff*           |number  |R        |Количество бонусных Medical Staff, актуально для Corporate Plan                                             |
| *exist_patient*         |number  |R        |Количество пациентов, актуально для Corporate Plan                                                          |
| *exist_staff*           |number  |R        |Количество Medical Staff, актуально для Corporate Plan                                                      |
| *failed_tests*          |number  |R        |Количество неверно проведенных измерений за сутки                                                           |
| *free_patients*         |number  |R        |Количество бесплатных пациентов согласно тарифного плана, актуально для Corporate Plan                      |
| *free_patients_left*    |number  |R        |Количество оставшихся бесплатных пациентов согласно тарифного плана, актуально для Corporate Plan           |
| *free_staff*            |number  |R        |Количество бесплатных Medical Staff согласно тарифного плана, актуально для Corporate Plan                  |
| *free_staff_left*       |number  |R        |Количество оставшихся бесплатных Medical Staff согласно тарифного плана, актуально для Corporate Plan       |
| *free_tests*            |number  |R        |Количество бесплатных измерений согласно тарифного плана                                                    |
| *free_tests_left*       |number  |R        |Количество оставшихся бесплатных измерений согласно тарифного плана                                         |
| *full_name*             |string  |R/W      |Полное имя пользователя                                                                                     |
| *login_email*           |string  |R/W      |Email пользователя                                                                                          |
| [*sex*](#gender)        |number  |R        |Пол пользователя                                                                                            |
| *successful_test*       |number  |R        |Количество корректно проведенных измерений                                                                  |
| *unpaid_invoice*        |number  |R        |Количество неоплаченных Invoice's                                                                           |
| *unviewed_measurements* |number  |R        |Количество непросмотренных измерений                                                                        |
| [*user_type*](#usertype)|number  |R        |Тип пользователя                                                                                            |
| *activation_code*       |number  |W        |Ключ активации                                                                                              |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/user/16 ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Update User

Изменение данных аккаунта пользователя системы.

**Method**: `/api/user/[user_id]`

HTTP request

> **PATCH** /api/user/14

Query parameters:

| **Parameters** |   **Type**   |       **Description**                |
|----------------|:------------:|:-------------------------------------|
|  *user_id*     |    string    | Уникальный идентификатор пользователя|

HTTP request header

> IF-Match:"d4d9f0f7afe5a1bd87f135ac804f0c5d024a0d05"

Request body

> JSON representation

```json
{
    "activation_code": "vsgghvvt21zn3fs1"
}
```

Fields:

|**Field**        |**Type**|**Right**|**Description**          |
|-----------------|:------:|:-------:|:------------------------|
|*activation_code*|string  |W        |Ключ активации системы   |

В случае смены пароля

> JSON representation

``` json
{
    "_pass_hash": "password",
    "password": "password"
}
```

Fields:

|**Field**        |**Type**|**Right**|**Description**          |
|-----------------|:------:|:-------:|:------------------------|
|*_pass_hash*     |string  |W        |Новый пароль             |
|*password*       |string  |W        |Старый пароль            |

В случае смены email

> JSON representation

``` json
{
    "login_email":"new-email@mail.test",
    "password":"password"
}
```

Fields:

|**Field**        |**Type**|**Right**|**Description**          |
|-----------------|:------:|:-------:|:------------------------|
|*login_email*    |string  |W        |email                    |
|*password*       |string  |W        |Пароль                   |

Response body

If successful, the response body contains data with the following structure:

> JSON representation

```json
{
    "_created": "2018-10-22 15:24:15",
    "_etag": "f00d2c9e24898bc1f4438c82da29dc6b23cb4cd8",
    "_id": 16,
    "_links": {
        "self": {
            "href": "user/16",
            "title": "User"
        }
    },
    "_status": "OK",
    "_updated": "2018-10-22 18:50:03"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

Set Activation Code

``` bash
http -v PATCH https://kolibri.one/api/user/16 ^
activation_code="vsgghvvt21zn3fs1" ^
IF-Match:"7813fd71ec34c407306a23f0b414e0a7d49c7cf9" ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

Change User full name

``` bash
http -v PATCH https://kolibri.one/api/user/16 ^
full_name="Ricky G. Arnone" ^
IF-Match:"f00d2c9e24898bc1f4438c82da29dc6b23cb4cd8" ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

### Profile

Methods:

Набор API endpoints для манипуляции над профилем пользователя системы.

|                **API Name**                                   |**HTTP Method**|      **Description**                   |
| --------------------------------------------------------------|:-------------:|:---------------------------------------|
| [/api/patient/[patient_id]](#patient-get)                     | GET           | get profile data                       |
| [/api/patient/[patient_id]](#patient-patch)                   | PATCH         | patch profile data                     |

[Menu](#kolibri-restful-api-manual)

---

#### Read Profile

Получение данных профиля пользователя системы.

**Method**: `/api/patient/[patient_id]`

HTTP request

> **GET** /api/patient/22

Query parameters

| **Parameters** |   **Type**   |       **Description**                           |
|----------------|:------------:|:------------------------------------------------|
|  *patient_id*     |    number    | The unique identifier of the user in the system |

**patient_id** - Данный параметр приходит в теле ответа метода [/api/user/[id]](#user-get) как **_self_patient**

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-22 15:24:15",
    "_deleted": false,
    "_etag": "419a838fb929715e4f59467854025755e8b48056",
    "_id": 22,
    "_links": {
        "collection": {
            "href": "patient",
            "title": "patient"
        },
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "patient/22",
            "title": "Patient"
        }
    },
    "_updated": "2018-10-22 20:36:48",
    "age": 32,
    "birth_day": "1986-02-23",
    "blood_type": 2,
    "custom_diseases": null,
    "diabetes": 0,
    "drugs": false,
    "executor": null,
    "full_name": "Ricky G. Arnone",
    "height": 180.0,
    "height_unit": "cm",
    "note": null,
    "phone": "(561) 555 55 55",
    "race": 1,
    "responsible": "Ricky G. Arnone",
    "responsible_staff": null,
    "rh_factor": 1,
    "sex": "male",
    "smoking": false,
    "unviewed_measurements": 0,
    "weight": 90.0,
    "weight_unit": "kg"
}
```

Fields:

|   **Field**                  |**Type**|**Right**|     **Description**                                                                                        |
|------------------------------|:------:|:-------:|:-----------------------------------------------------------------------------------------------------------|
|*_created*                    |string  |R        |Дата создания записи                                                                                        |
|*_deleted*                    |bool    |R        |Soft delete                                                                                                 |
|*_etag*                       |string  |R        |ETag or entity tag                                                                                          |
|*_id*                         |number  |R        |Уникальный идентификатор профиля                                                                            |
|*_updated*                    |string  |R        |Дата последнего обновления записи                                                                           |
|*age*                         |number  |R        |Возраст                                                                                                     |
|*birth_day*                   |string  |R\W      |Дата рождения, в User Profile выставляется один раз и изменению не подлежит                                 |
|[*blood_type*](#bloodtype)    |number  |R\W      |Группа крови                                                                                                |
|*custom_diseases*             |string  |R\W      |Индивидуальные болезни, актуально для Corporate Plan                                                        |
|*diabetes*                    |number  |R\W      |Наличие диабета                                                                                             |
|*drugs*                       |bool    |R\W      |Наличие наркотической зависимости                                                                           |
|*executor*                    |string  |R        |Создатель профиля, актуально для Corporate Plan                                                             |
|*full_name*                   |string  |R\W      |Полное имя, актуально для Corporate Plan                                                                    |
|*height*                      |number  |R\W      |Рост                                                                                                        |
|[*height_unit*](#heightunits) |string  |R\W      |Единицы измерения роста                                                                                     |
|*note*                        |string  |R\W      |Заметки, актуально для Corporate Plan                                                                       |
|*phone*                       |string  |R\W      |Номер телефона                                                                                              |
|[*race*](#race)               |number  |R\W      |Раса                                                                                                        |
|*responsible*                 |string  |R        |Ответственный, актуально для Corporate Plan                                                                 |
|*responsible_staff*           |string  |R        |Ответственный Medical Staff, актуально для Corporate Plan                                                   |
|[*rh_factor*](#bloodrhfactor) |number  |R\W      |Резус фактор                                                                                                |
|[*sex*](#gender)              |string  |R\W      |Пол                                                                                                         |
|*smoking*                     |bool    |R\W      |Наличие табачной зависимости                                                                                |
|*unviewed_measurements*       |number  |R        |Количество непросмотренных измерений, актуально для Corporate Plan                                          |
|*weight*                      |number  |R\W      |Вес                                                                                                         |
|[*weight_unit*](#weightunits) |string  |R\W      |Единицы измерения веса                                                                                      |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/patient/22 ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Update Profile

Изменение данных профиля пользователя системы.

**Method**: `/api/patient/[patient_id]`

HTTP request

> **PATCH** /api/patient/22

Query parameters:

| **Parameters** |   **Type**   |       **Description**                |
|----------------|:------------:|:-------------------------------------|
|  *patient_id*  |    string    | Уникальный идентификатор профиля     |

HTTP request header

> IF-Match:"d4d9f0f7afe5a1bd87f135ac804f0c5d024a0d05"

Request body

> JSON representation

``` json
{
    "birth_day": "1986-02-23",
    "blood_type": 2,
    "height": 180,
    "phone": "(561) 555 55 55",
    "race": 1,
    "rh_factor": 1,
    "sex": "male",
    "weight": 90
}
```

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-22 15:24:15",
    "_deleted": false,
    "_etag": "419a838fb929715e4f59467854025755e8b48056",
    "_id": 22,
    "_links": {
        "self": {
            "href": "patient/22",
            "title": "Patient"
        }
    },
    "_status": "OK",
    "_updated": "2018-10-22 20:36:48"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v PATCH https://kolibri.one/api/patient/22 ^
blood_type:=2 ^
birth_day="1986-02-23" ^
height:=180 ^
phone="(561) 555 55 55" ^
race:=1 ^
rh_factor:=1 ^
sex="male" ^
weight:=90 ^
IF-Match:"17935586e8da6e75358f748c6ab7986b59117566" ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

### System settings

Набор API endpoints для манипуляции над системными настройками пользователя системы.

Methods:

|                **API Name**                                          |**HTTP Method**|      **Description**                   |
| ---------------------------------------------------------------------|:-------------:|:---------------------------------------|
| [/api/system_settings](#system-settings-get)                         | GET           | get system settings data               |
| [/api/system_settings/[system_settings_id]](#system-settings-patch)  | PATCH         | patch system settings data             |

[Menu](#kolibri-restful-api-manual)

---

#### Read System settings

Получение данных системных настроек пользователя системы.

**Method**: `/api/system_settings`

HTTP request

> **GET** /api/system_settings

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_items": [
        {
            "_created": "2018-10-22 15:24:16",
            "_etag": "a9092cc5265a2b90d6b9baa99c32dd1db7fd751e",
            "_id": 15,
            "_links": {
                "self": {
                    "href": "system_settings/15",
                    "title": "System_setting"
                }
            },
            "_updated": "2018-10-22 15:24:16",
            "country": 220,
            "currency": "USD",
            "language": "en",
            "test_units": "mmol"
        }
    ],
    "_links": {
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "system_settings",
            "title": "system_settings"
        }
    },
    "_meta": {
        "max_results": 25,
        "page": 1,
        "total": 1
    }
}
```

Fields:

|   **Field**                  |**Type**|**Right**|     **Description**                                                                                        |
|------------------------------|:------:|:-------:|:-----------------------------------------------------------------------------------------------------------|
|*_items*                      |Object  |R        | Service objects, массив объектов типа System Settings, 0 элемент всегда относится к пользователю           |
|*_links*                      |Object  |R        | Service objects                                                                                            |
|*_meta*                       |Object  |R        | Service objects                                                                                            |
|*_created*                    |string  |R        | Дата создания записи                                                                                       |
|*_etag*                       |string  |R        | ETag or entity tag                                                                                         |
|*_id*                         |number  |R        | Уникальный идентификатор системных настроек                                                                |
|*_updated*                    |string  |R        | Дата последнего обновления записи                                                                          |
|*country*                     |number  |R        | ID Страны в системе                                                                                        |
|*currency*                    |string  |R/W      | Название используемой валюты                                                                               |
|*language*                    |string  |R/W      | Название используемого языкового пакета                                                                    |
|[*test_units*](#testunits)    |string  |R/W      | Название используемой единицы измерения                                                                    |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/system_settings ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Update System settings

Изменение данных системных настроек пользователя системы.

**Method**: `/api/system_settings/[system_settings_id]`

Query parameters:

| **Parameters**       |   **Type**   |       **Description**                            |
|----------------------|:------------:|:-------------------------------------------------|
|*system_settings_id*  |    string    | Уникальный идентификатор системных настроек `_id`|

HTTP request

> **PATCH** /api/system_settings/15

HTTP request header

> IF-Match:"a9092cc5265a2b90d6b9baa99c32dd1db7fd751e"

Request body

> JSON representation

``` json
{
    "currency": "EUR",
    "language": "es",
    "test_units": "mg"
}
```

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-22 15:24:16",
    "_etag": "0fb774f8e8a3f14913fa579f96ec96073de50509",
    "_id": 15,
    "_links": {
        "self": {
            "href": "system_settings/15",
            "title": "System_setting"
        }
    },
    "_status": "OK",
    "_updated": "2018-10-22 21:08:19"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v PATCH https://kolibri.one/api/system_settings/15 ^
currency="EUR" ^
language="es" ^
test_units="mg" ^
IF-Match:"a9092cc5265a2b90d6b9baa99c32dd1db7fd751e" ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

### Email notification preference

Набор API endpoints для манипуляции над настройками почтовых рассылок пользователя системы.

Methods:

|                **API Name**                                                      |**HTTP Method**|      **Description**                     |
| ---------------------------------------------------------------------------------|:-------------:|:-----------------------------------------|
| [/api/email_notification_preference](#email-notification-preference-get)         | GET           | get email notification preference data   |
| [/api/email_notification_preference/[id]](#email-notification-preference-patch)  | PATCH         | patch email notification preference data |

[Menu](#kolibri-restful-api-manual)

---

#### Read Email notification preference

Получение настроек почтовых рассылок пользователя системы.

**Method**: `/api/email_notification_preference`

HTTP request

> **GET** /api/email_notification_preference

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_items": [
        {
            "_created": "2018-10-22 15:24:16",
            "_etag": "e48043efec34a5a0afa6eb91f9703d4563710ebc",
            "_id": 13,
            "_links": {
                "self": {
                    "href": "email_notification_preference/13",
                    "title": "Email_notification_preference"
                }
            },
            "_updated": "2018-10-22 15:24:16",
            "advertising": true,
            "invoice_generation": true,
            "invoice_processing": true,
            "proposition": true
        }
    ],
    "_links": {
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "email_notification_preference",
            "title": "email_notification_preference"
        }
    },
    "_meta": {
        "max_results": 25,
        "page": 1,
        "total": 1
    }
}
```

Fields:

|   **Field**                  |**Type**|**Right**|     **Description**                                                                                            |
|------------------------------|:------:|:-------:|:---------------------------------------------------------------------------------------------------------------|
|*_items*                      |Object  |R        | Service objects, массив объектов типа Email Notification Preference, 0 элемент всегда относится к пользователю |
|*_links*                      |Object  |R        | Service objects                                                                                                |
|*_meta*                       |Object  |R        | Service objects                                                                                                |
|*_created*                    |string  |R        | Дата создания записи                                                                                           |
|*_etag*                       |string  |R        | ETag or entity tag                                                                                             |
|*_id*                         |number  |R        | Уникальный идентификатор системных настроек                                                                    |
|*_updated*                    |string  |R        | Дата последнего обновления записи                                                                              |
|*advertising*                 |bool    |R/W      | Отображает возможность получения рекламы с ресурса                                                             |
|*invoice_generation*          |bool    |R/W      | Отображает возможность получения сгенерированных Invoices с ресурса                                            |
|*invoice_processing*          |bool    |R/W      | Отображает возможность получения процесса обработки Invoices с ресурса                                         |
|*proposition*                 |bool    |R/W      | Отображает возможность получения прежложений с ресурса                                                         |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/email_notification_preference ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Update Email notification preference

Изменение настроек почтовых рассылок пользователя системы.

**Method**: `/api/email_notification_preference/[email_notification_preference_id]`

HTTP request

> **PATCH** /api/email_notification_preference/13

| **Parameters**                     |   **Type**   |       **Description**                            |
|------------------------------------|:------------:|:-------------------------------------------------|
|*email_notification_preference_id*  |    string    | Уникальный идентификатор настроек `_id`          |

HTTP request header

> IF-Match:"e48043efec34a5a0afa6eb91f9703d4563710ebc"

Request body

> JSON representation

``` json
{
    "advertising": true,
    "invoice_generation": true,
    "invoice_processing": true,
    "proposition": true
}
```

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-22 15:24:16",
    "_etag": "7a34aaf53a06e421ca7de7aa55ea95244c1098b4",
    "_id": 13,
    "_links": {
        "self": {
            "href": "email_notification_preference/13",
            "title": "Email_notification_preference"
        }
    },
    "_status": "OK",
    "_updated": "2018-10-22 21:29:21"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v PATCH https://kolibri.one/api/email_notification_preference/13 ^
advertising:=true ^
invoice_generation:=true ^
invoice_processing:=true ^
proposition:=true ^
IF-Match:"e48043efec34a5a0afa6eb91f9703d4563710ebc" ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

### Additional information

Набор API endpoints для манипуляции над дополнительными данными пользователя с типом плана Corporate.

Methods:

|                **API Name**                                                      |**HTTP Method**|      **Description**                     |
| ---------------------------------------------------------------------------------|:-------------:|:-----------------------------------------|
| [/api/additional_information](#additional-information-get)                       | GET           | get additional information data          |
| [/api/additional_information](#additional-information-post)                      | POST          | post additional information data         |
| [/api/additional_information/[id]](#additional-information-patch)                | PATCH         | patch additional information data        |

[Menu](#kolibri-restful-api-manual)

---

#### Read Additional Information

Получение дополнительных данных пользователя системы Corporate.

**Method**: `/api/additional_information`

HTTP request

> **GET** /api/additional_information

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_items": [{
        "_created": "2018-11-20 16:22:42",
        "_etag": "0217b0c1504442584a66a2894676ef284fbee716",
        "_id": 1,
        "_links": {
            "self": {
                "href": "additional_information/1",
                "title": "Additional_information"
            }
        },
        "_updated": "2018-11-20 16:22:42",
        "_user_id": 3,
        "clinic_address": "2668 Pine Boulevard",
        "clinic_name": "American Medical Center",
        "clinic_phone": "(364) 913 9511",
        "doctor_category": "Internal Medicine Specialist",
        "doctor_phone": "(971) 252 2133",
        "doctor_science_degree": "Sc.D",
        "doctor_specialization": "Cardiothoracic anesthesiology",
        "id": 1
    }],
    "_links": {
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "additional_information?max_results=0",
            "title": "additional_information"
        }
    }
}
```

Fields:

|   **Field**                  |**Type**|**Right**|     **Description**                                                                                        |
|------------------------------|:------:|:-------:|:-----------------------------------------------------------------------------------------------------------|
|*_items*                      |Object  |R        |System Objects, массив объектов типа Additional Information, 0 элемент всегда относится к пользователю      |
|*_links*                      |Object  |R        |System Objects                                                                                              |
|*_created*                    |string  |R        |Дата создания записи                                                                                        |
|*_etag*                       |string  |R        |ETag or entity tag                                                                                          |
|*_id*                         |number  |R        |Уникальный идентификатор профиля                                                                            |
|*_updated*                    |string  |R        |Дата последнего обновления записи                                                                           |
|*id*                          |number  |R\W      |ID записи                                                                                                   |
|*_user_id*                    |number  |R\W      |ID пользователя к которому относится данные                                                                 |
|*clinic_address*              |string  |R\W      |Адрес клиники                                                                                               |
|*clinic_name*                 |string  |R\W      |Название клиники                                                                                            |
|*clinic_phone*                |string  |R\W      |Номер телефона клиники                                                                                      |
|*doctor_category*             |string  |R\W      |Докторская категория                                                                                        |
|*doctor_phone*                |string  |R\W      |Номер телефона доктора                                                                                      |
|*doctor_science_degree*       |string  |R\W      |Научная степень доктора                                                                                     |
|*doctor_specialization*       |string  |R\W      |Специализация доктора                                                                                       |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/additional_information ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Update additional information

Изменение дополнительных данных пользователя системы Corporate.

**Method**: `/api/additional_information/[id]`

HTTP request

> **PATCH** /api/additional_information/1

Query parameters:

| **Parameters** |   **Type**   |       **Description**                |
|----------------|:------------:|:-------------------------------------|
|  *id*          |    number    | Уникальный идентификатор записи      |

HTTP request header

> IF-Match:"d4d9f0f7afe5a1bd87f135ac804f0c5d024a0d05"

Request body

> JSON representation

``` json
{
    "clinic_address": "2668 Pine Boulevard",
    "clinic_name": "American Medical Center",
    "clinic_phone": "2668 Pine Boulevard",
    "doctor_category": "Internal Medicine Specialist",
    "doctor_phone": "(971) 252 2133",
    "doctor_science_degree": "Sc.D",
    "doctor_specialization": "Cardiothoracic anesthesiology"
}
```

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-22 15:24:15",
    "_deleted": false,
    "_etag": "419a838fb929715e4f59467854025755e8b48056",
    "_id": 1,
    "_links": {
        "self": {
            "href": "additional_information/1",
            "title": "AdditionalInformation"
        }
    },
    "_status": "OK",
    "_updated": "2018-10-22 20:36:48"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v PATCH https://kolibri.one/api/additional_information/1 ^
clinic_address= "2668 Pine Boulevard" ^
clinic_name= "American Medical Center" ^
clinic_phone= "2668 Pine Boulevard" ^
doctor_category= "Internal Medicine Specialist" ^
doctor_phone= "(971) 252 2133" ^
doctor_science_degree= "Sc.D" ^
doctor_specialization= "Cardiothoracic anesthesiology" ^
IF-Match:"17935586e8da6e75358f748c6ab7986b59117566" ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Create additional information

Создание дополнительных данных пользователя системы Corporate.

**Method**: `/api/additional_information`

HTTP request

> **POST** /api/additional_information

Request body

> JSON representation

``` json
{
    "clinic_address": "2668 Pine Boulevard",
    "clinic_name": "American Medical Center",
    "clinic_phone": "2668 Pine Boulevard",
    "doctor_category": "Internal Medicine Specialist",
    "doctor_phone": "(971) 252 2133",
    "doctor_science_degree": "Sc.D",
    "doctor_specialization": "Cardiothoracic anesthesiology"
}
```

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-22 15:24:15",
    "_deleted": false,
    "_etag": "419a838fb929715e4f59467854025755e8b48056",
    "_id": 1,
    "_links": {
        "self": {
            "href": "additional_information/1",
            "title": "AdditionalInformation"
        }
    },
    "_status": "OK",
    "_updated": "2018-10-22 20:36:48"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v POST https://kolibri.one/api/additional_information ^
clinic_address= "2668 Pine Boulevard" ^
clinic_name= "American Medical Center" ^
clinic_phone= "2668 Pine Boulevard" ^
doctor_category= "Internal Medicine Specialist" ^
doctor_phone= "(971) 252 2133" ^
doctor_science_degree= "Sc.D" ^
doctor_specialization= "Cardiothoracic anesthesiology" ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

### Finance

#### Invoice

Набор API endpoints для манипуляции над счет фактурами пользователя системы.

Methods:

|                **API Name**                                                      |**HTTP Method**|      **Description**                     |
| ---------------------------------------------------------------------------------|:-------------:|:-----------------------------------------|
| [/api/invoice/[id]](#read-invoice)                                               | GET           | Get current invoice data                 |
| [/api/invoice/[id]](#update-invoice)                                             | PATCH         | Patch current invoice data               |
| [/api/invoice](#read-invoices-collection)                                        | GET           | Get all user invoices                    |
| [/api/invoice](#create-invoice)                                                  | POST          | Create invoice                           |
| [/api/invoice/[id]](#delete-invoice)                                             | DELETE        | Delete invoice                           |
| [/api/invoice/[int:invoice_id]/print](#generate-pdf-invoice)                     | GET           | Generate PDF invoice                     |
| [/api/invoice/[int:invoice_id]/send](#send-invoice-via-email)                    | POST          | Send invoice via email                   |
| [/api/invoice/[int:invoice_id]/pay](#pay-invoice)                                | POST          | Pay invoice                              |
| [/api/invoice/[int:invoice_id]/pay/solve](#solve-invoice)                        | GET           | Solve invoice                            |

[Menu](#kolibri-restful-api-manual)

---

##### Read invoice

Получение счета фактуры пользователя системы.

**Method**: `/api/invoice/[id]`

HTTP request

> **GET** /api/invoice/14

Query parameters:

| **Parameters** |   **Type**   |**Description**|
|----------------|:------------:|:--------------|
|  *id*          |    number    | Invoice ID    |

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-22 21:50:01",
    "_etag": "0bbd184448862094179426ccd4670cc33f55faa3",
    "_id": 14,
    "_links": {
        "collection": {
            "href": "invoice",
            "title": "invoice"
        },
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "invoice/14",
            "title": "Invoice"
        }
    },
    "_updated": "2018-10-22 21:50:01",
    "amount": 2.0,
    "currency": "USD",
    "description": "Balance replenishment",
    "issued_date": "2018-10-22 21:50:01",
    "payment_date": "2018-10-22 21:50:01",
    "payment_method": "PayPal",
    "replenishment_amount": 0.0,
    "status": "unpaid",
    "status_text": "Unpaid"
}
```

Fields:

|   **Field**                  |**Type**|**Right**|     **Description**                          |
|------------------------------|:------:|:-------:|:---------------------------------------------|
| *_created*                   |string  |R        |Дата создания записи                          |
| *_etag*                      |string  |R        |ETag or entity tag                            |
| *_id*                        |number  |R        |Уникальный идентификатор invoice              |
| *_updated*                   |string  |R        |Дата последнего обновления записи             |
| *amount*                     |float   |R/W      |Сумма счета                                   |
| *currency*                   |string  |R/W      |Валюта счета                                  |
| *description*                |string  |R        |Описание счета                                |
| *issued_date*                |string  |R        |Дата создания счета                           |
| *payment_date*               |string  |R        |Дата оплаты счета                             |
| *payment_method*             |string  |R/W      |Способ оплаты счета                           |
| *replenishment_amount*       |float   |R        |Оплаченная сумма счета                        |
| *status*                     |string  |R        |Статус счета                                  |
| *status_text*                |string  |R        |Статус счета                                  |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/invoice/14 ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

##### Invoice with Transaction

**Method**: `/api/invoice/[id]?embedded={"transaction": 1}`

HTTP request

> **GET** /api/invoice/14?embedded={"transaction": 1}

Request body

> The request body must be empty.

Query parameters:

| **Parameters** |   **Type**   |**Description**                            |
|----------------|:------------:|:------------------------------------------|
|  *id*          |    number    | Invoice ID                                |
|  *embedded*    |    string    | Добавляет в тело ответа связанный ресурс  |

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-22 21:50:01",
    "_etag": "0bbd184448862094179426ccd4670cc33f55faa3",
    "_id": 14,
    "_links": {
        "collection": {
            "href": "invoice",
            "title": "invoice"
        },
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "invoice/14",
            "title": "Invoice"
        }
    },
    "_updated": "2018-10-22 22:09:33",
    "amount": 2.0,
    "currency": "USD",
    "description": "Balance replenishment",
    "issued_date": "2018-10-22 21:50:01",
    "payment_date": "2018-10-22 22:09:33",
    "payment_method": "PayPal",
    "replenishment_amount": 2.0,
    "status": "paid",
    "status_text": "Paid",
    "transaction": [
        {
            "_created": "2018-10-22 22:09:33",
            "_etag": "35ab40193b1ce27054984470649ffbb4f8ede567",
            "_id": 9,
            "_updated": "2018-10-22 22:09:33",
            "amount": 2.0,
            "id": 9,
            "payment_method": "PayPal",
            "timestamp": "2018-10-22 22:09:33",
            "transaction_id": "PAY-7W28773426671583LLPHEVBI"
        }
    ]
}
```

Fields:

|   **Field**                  |**Type**|**Right**|     **Description**                                 |
|------------------------------|:------:|:-------:|:----------------------------------------------------|
| *_created*                   |string  |R        |Дата создания записи                                 |
| *_etag*                      |string  |R        |ETag or entity tag                                   |
| *_id*                        |number  |R        |Уникальный идентификатор invoice                     |
| *_updated*                   |string  |R        |Дата последнего обновления записи                    |
| *amount*                     |float   |R/W      |Сумма счета                                          |
| *currency*                   |string  |R/W      |Валюта счета                                         |
| *description*                |string  |R        |Описание счета                                       |
| *issued_date*                |string  |R        |Дата создания счета                                  |
| *payment_date*               |string  |R        |Дата оплаты счета                                    |
| *payment_method*             |string  |R/W      |Способ оплаты счета                                  |
| *replenishment_amount*       |float   |R        |Оплаченная сумма счета                               |
| *status*                     |string  |R        |Статус счета                                         |
| *status_text*                |string  |R        |Статус счета                                         |
| *transaction*                |Object  |R        |Связанный объект типа [Transaction](#transaction)    |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET "https://kolibri.one/api/invoice/14?embedded={\"transaction\": 1}" ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

##### Create invoice

Создание счета фактуры пользователя системы.

**Method**: `/api/invoice`

HTTP request

> **POST** /api/invoice

Request body

> JSON representation

``` json
{
    "amount": 2,
    "currency": "USD",
    "payment_method": "PayPal",
    "description_id": "balance_replenishment"
}
```

Fields:

|   **Field**    |   **Type**   |**Right**|  **Description**     |
|----------------|:------------:|:-------:|:---------------------|
|*amount*        |    number    |W        | Сумма для пополнения |
|*currency*      |    string    |W        | Валюта               |
|*payment_method*|    string    |W        | Способ пополнения    |
|*description_id*|    string    |W        | описание             |

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-22 23:03:01",
    "_etag": "15ba6841db4b901cf9ebe8a8b9ea5b285c5936e5",
    "_id": 17,
    "_links": {
        "self": {
            "href": "invoice/17",
            "title": "Invoice"
        }
    },
    "_status": "OK",
    "_updated": "2018-10-22 23:03:01"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v POST https://kolibri.one/api/invoice ^
amount:=2 ^
currency="USD" ^
payment_method="PayPal" ^
description_id="balance_replenishment" ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

##### Update invoice

Изменение счета фактуры пользователя системы.

**Method**: `/api/invoice/[id]`

Query parameters:

| **Parameters** |   **Type**   |**Description**|
|----------------|:------------:|:--------------|
|  *id*          |    number    | Invoice ID    |

HTTP request

> **PATCH** /api/invoice/14

Request body

``` json
{
    "amount": 5,
    "currency": "EUR",
    "payment_method": "UnionPay"
}
```

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-22 22:54:31",
    "_etag": "d11f27d7bb1861d701926ef32239e859983e2fab",
    "_id": 16,
    "_links": {
        "self": {
            "href": "invoice/16",
            "title": "Invoice"
        }
    },
    "_status": "OK",
    "_updated": "2018-10-22 23:12:22"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v PATCH https://kolibri.one/api/invoice/16 ^
amount:=5 ^
currency="EUR" ^
payment_method="UnionPay" ^
IF-Match:"8842947c4f0ae7b3118aaf0ad0badf2d6dd83a51" ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

##### Delete invoice

Удаление счета фактуры пользователя системы.

**Method**: `/api/invoice/[id]`

Query parameters:

| **Parameters** |   **Type**   |**Description**|
|----------------|:------------:|:--------------|
|  *id*          |    number    | Invoice ID    |

HTTP request

> **DELETE** /api/invoice/14

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> The Response body must be empty.

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v DELETE https://kolibri.one/api/invoice/16 ^
If-Match:"d11f27d7bb1861d701926ef32239e859983e2fab" ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0.0mJms9nHw6CLq9qgZrin_qEJLeYrx4-Lpu8NKL7S510"
```

[Menu](#kolibri-restful-api-manual)

---

##### Read invoices collection

Получение коллекции счетов фактуры пользователя системы.

**Method**: `/api/invoice`

Query parameters:

| **Parameters** |   **Type**   |**Description**         |
|----------------|:------------:|:-----------------------|
|  *sort*        |    string    |?sort=[('_created',-1)] |

Сортировка выборки по дате создания записи в обратном порядке.

HTTP request

> **GET** /api/invoice

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_items": [
        {
            "_created": "2018-10-22 21:50:01",
            "_etag": "0bbd184448862094179426ccd4670cc33f55faa3",
            "_id": 14,
            "_links": {
                "self": {
                    "href": "invoice/14",
                    "title": "Invoice"
                }
            },
            "_updated": "2018-10-22 21:50:01",
            "amount": 2.0,
            "currency": "USD",
            "description": "Balance replenishment",
            "issued_date": "2018-10-22 21:50:01",
            "payment_date": "2018-10-22 21:50:01",
            "payment_method": "PayPal",
            "replenishment_amount": 0.0,
            "status": "unpaid",
            "status_text": "Unpaid"
        }
    ],
    "_links": {
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "invoice",
            "title": "invoice"
        }
    },
    "_meta": {
        "max_results": 25,
        "page": 1,
        "total": 1
    }
}
```

Fields:

|   **Field**                  |**Type**|**Right**|     **Description**                                                 |
|------------------------------|:------:|:-------:|:--------------------------------------------------------------------|
|*_items*                      |Object  | R       | System Objects, массив объектов типа [Invoice](#invoice)            |
|*_links*                      |Object  | R       | System Objects                                                      |
|*_meta*                       |Object  | R       | System Objects                                                      |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/invoice ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

Get all invoices with SORT

``` bash
http -v GET https://kolibri.one/api/invoice?sort=[('_created',-1)] ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

##### Generate PDF invoice

Создание PDF документа счета фактуры пользователя системы.

**Method**: `/api/invoice/[int:invoice_id]/print`

Query parameters:

| **Parameters** |   **Type**   |**Description**|
|----------------|:------------:|:--------------|
|  *invoice_id*  |    number    | Invoice ID    |

HTTP request

> **GET** /api/invoice/14/print

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

+-----------------------------------------+

| NOTE: binary data not shown in terminal |

+-----------------------------------------+

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/invoice/14/print ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

##### Send invoice via email

Создание PDF документа счета фактуры пользователя системы и отправление на заданный email адрес.

**Method**: `/api/invoice/[int:invoice_id]/send`

Query parameters:

| **Parameters** |   **Type**   |**Description**|
|----------------|:------------:|:--------------|
|  *invoice_id*  |    number    | Invoice ID    |

HTTP request

> **POST** /api/invoice/14/send

Request body

``` json
{
    "recipient": "qjrp@mailfs.com"
}
```

Fields:

|**Field**        |**Type**|**Right**|**Description**          |
|-----------------|:------:|:-------:|:------------------------|
|*recipient*      |string  |W        |email адрес получателя   |

Response body

If successful, the response body contains data with the following structure:

``` json
{
    "_status": "OK"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v POST https://kolibri.one/api/invoice/14/send ^
recipient="qjrp@mailfs.com" ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

##### Pay invoice

Оплата счета фактуры пользователя системы с перенаправлением на платежную систему.

**Method**: `/api/invoice/<int:invoice_id>/pay`

Query parameters:

| **Parameters** |   **Type**   |**Description**|
|----------------|:------------:|:--------------|
|  *invoice_id*  |    number    | Invoice ID    |

HTTP request

> **POST** /api/invoice/14/pay

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

``` json
{
    "_status": "OK",
    "redirect": "https://www.sandbox.paypal.com/cgi-bin/webscr?cmd=_express-checkout&token=EC-5GS120221W3787333"
}
```

| **Parameters** |   **Type**   |**Description**                    |
|----------------|:------------:|:----------------------------------|
|  *redirect*    |    string    | Redirect Url to Payment System    |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v POST https://kolibri.one/api/invoice/15/pay ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

##### Solve invoice

Проверка подтверждения оплаты счета фактуры пользователя системы.

**Method**: `/api/invoice/[int:invoice_id]/pay/solve`

HTTP request

> **GET** /api/invoice/14/pay/solve

Request body

> The request body must be empty.

Query parameters:

| **Parameters** |   **Type**   |**Description**|
|----------------|:------------:|:--------------|
|  *invoice_id*  |    number    | Invoice ID    |

Данное API используется исключительно платежной системой для проверки проведенного платежа.

[Menu](#kolibri-restful-api-manual)

---

#### Transaction

Набор API endpoints для манипуляции над проведенными транзакциями пользователя системы.

Methods:

|                **API Name**                                                      |**HTTP Method**|      **Description**                     |
| ---------------------------------------------------------------------------------|:-------------:|:-----------------------------------------|
| [/api/transaction/[id]](#read-transaction)                                       | GET           | Get current transaction data             |
| [/api/transaction](#read-transaction-collection)                                 | GET           | Get all user transactions                |

[Menu](#kolibri-restful-api-manual)

---

##### Read transaction

Получение данных о проведенной транзакции пользователя системы.

**Method**: `/api/transaction/[id]`

Query parameters:

| **Parameters** |   **Type**   |**Description**|
|----------------|:------------:|:--------------|
|  *id*          |    number    |Transaction ID |

HTTP request

> **GET** /api/transaction/9

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-22 22:09:33",
    "_etag": "35ab40193b1ce27054984470649ffbb4f8ede567",
    "_id": 9,
    "_links": {
        "collection": {
            "href": "transaction",
            "title": "transaction"
        },
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "transaction/9",
            "title": "Transaction"
        }
    },
    "_updated": "2018-10-22 22:09:33",
    "amount": 2.0,
    "payment_method": "PayPal",
    "timestamp": "2018-10-22 22:09:33",
    "transaction_id": "PAY-7W28773426671583LLPHEVBI"
}
```

Fields:

|   **Field**                  |**Type**|**Right**|     **Description**                          |
|------------------------------|:------:|:-------:|:---------------------------------------------|
|*_created*                    |string  |R        |Дата создания записи                          |
|*_etag*                       |string  |R        |ETag or entity tag                            |
|*_id*                         |string  |R        |Уникальный идентификатор transaction          |
|*_updated*                    |string  |R        |Дата последнего обновления записи             |
|*amount*                      |float   |R        |Сумма транзакции                              |
|*payment_method*              |string  |R        |Способ оплаты                                 |
|*timestamp*                   |string  |R        |Дата транзакции                               |
|*transaction_id*              |string  |R        |Идентификатор транзакции                      |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/transaction/9 ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

##### Read transaction collection

Получение коллекции данных о проведенных транзакциях пользователя системы.

**Method**: `/api/transaction`

HTTP request

> **GET** /api/transaction

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_items": [
        {
            "_created": "2018-10-22 22:09:33",
            "_etag": "35ab40193b1ce27054984470649ffbb4f8ede567",
            "_id": 9,
            "_links": {
                "self": {
                    "href": "transaction/9",
                    "title": "Transaction"
                }
            },
            "_updated": "2018-10-22 22:09:33",
            "amount": 2.0,
            "id": 9,
            "payment_method": "PayPal",
            "timestamp": "2018-10-22 22:09:33",
            "transaction_id": "PAY-7W28773426671583LLPHEVBI"
        }
    ],
    "_links": {
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "transaction",
            "title": "transaction"
        }
    },
    "_meta": {
        "max_results": 25,
        "page": 1,
        "total": 1
    }
}
```

Fields:

|   **Field**                  |**Type**|**Right**|     **Description**                                                 |
|------------------------------|:------:|:-------:|:--------------------------------------------------------------------|
|*_items*                      |Object  | R       | System Objects, массив объектов типа [Transaction](#transaction)    |
|*_links*                      |Object  | R       | System Objects                                                      |
|*_meta*                       |Object  | R       | System Objects                                                      |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/transaction ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

#### User Balance History

Набор API endpoints для манипуляции над историей операций с балансом пользователя системы.

Methods:

|                **API Name**                                                      |**HTTP Method**|      **Description**                     |
| ---------------------------------------------------------------------------------|:-------------:|:-----------------------------------------|
| [/api/user_balance_history](#read-user-balance-history-collection)               | GET           | Get user balance history collection      |

[Menu](#kolibri-restful-api-manual)

---

##### Read User Balance History collection

Получение коллекции данных операций с балансом пользователя системы.

**Method**: `/api/user_balance_history`

Query parameters:

| **Parameters** |   **Type**   |**Description**       |
|----------------|:------------:|:---------------------|
|  *sort*        |    string    | [('_created',-1)]    |

HTTP request

> **GET** /api/user_balance_history

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_items": [
        {
            "_created": "2018-10-22 22:09:33",
            "_etag": "5f476367de86bb6b907bc9a3a9491ef6d48f19da",
            "_id": 7,
            "_invoice_id": 14,
            "_links": {
                "self": {
                    "href": "user_balance_history/7",
                    "title": "User_balance_history"
                }
            },
            "_updated": "2018-10-22 22:09:33",
            "amount": 2.0,
            "currency": "USD",
            "description": "Balance replenishment",
            "measurements_id": null,
            "operation": 1,
            "operation_text": "replenishment",
            "operation_type": 2,
            "timestamp": "2018-10-22 22:09:33"
        }
    ],
    "_links": {
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "user_balance_history?sort=[('_created',-1)]",
            "title": "user_balance_history"
        }
    },
    "_meta": {
        "max_results": 25,
        "page": 1,
        "total": 1
    }
}
```

Fields:

|   **Field**                  |**Type**|**Right**|     **Description**                                                 |
|------------------------------|:------:|:-------:|:--------------------------------------------------------------------|
|*_items*                      |Object  | R       | System Objects, массив объектов типа UserBalanceHistory             |
|*_links*                      |Object  | R       | System Objects                                                      |
|*_meta*                       |Object  | R       | System Objects                                                      |
|*_created*                    |string  | R       | Дата создания записи                                                |
|*_etag*                       |string  | R       | ETag or entity tag                                                  |
|*_id*                         |string  | R       | Уникальный идентификатор записи                                     |
|*_invoice_id*                 |string  | R       | Номер Invoice                                                       |
|*_updated*                    |string  | R       | Дата последнего обновления записи                                   |
|*amount*                      |string  | R       | Сумма счета                                                         |
|*currency*                    |string  | R       | Валюта счета                                                        |
|*description*                 |string  | R       | Описание счета                                                      |
|*measurements_id*             |string  | R       | Номер проведенного измерения                                        |
|*operation*                   |string  | R       | Операция                                                            |
|*operation_text*              |string  | R       | Текстовое значение операции                                         |
|*operation_type*              |string  | R       | Тип операции                                                        |
|*timestamp*                   |string  | R       | Дата пользователя                                                   |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/user_balance_history ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

Get all user balance history with SORT

``` bash
http -v GET https://kolibri.one/api/user_balance_history?sort=[('_created',-1)] ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Plans

#### Plan Settings

Набор API endpoints для манипуляции над пересональным планом пользователя.

Methods:

|                **API Name**                                                      |**HTTP Method**|      **Description**                     |
| ---------------------------------------------------------------------------------|:-------------:|:-----------------------------------------|
| [/api/user_tarification_plan](#read-user-tarification-plan)                      | GET           | Get user User Tarification Plan          |
| [/api/user_tarification_plan/[id]](#update-user-tarification-plan)               | PATCH         | Update user User Tarification Plan       |

[Menu](#kolibri-restful-api-manual)

---

##### Read User Tarification Plan

Получение данных пересонального плана пользователя.

**Method**: `/api/user_tarification_plan`

HTTP request

> **GET** /api/user_tarification_plan

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_items": [{
        "_created": "2018-10-16 18:34:29",
        "_etag": "f1f7b571ca6c8d4c670c47747aafd193daa669ad",
        "_id": 1,
        "_links": {
            "self": {
                "href": "user_tarification_plan/1",
                "title": "User_tarification_plan"
            }
        },
        "_updated": "2018-10-23 13:12:40",
        "activation_date": "2018-10-16 18:56:21",
        "auto_renewal": false,
        "bonus_measurement": 0,
        "bonus_patient": 0,
        "bonus_staff": 0,
        "days_left": 24,
        "last_renewal": "2018-10-16 18:56:21",
        "next_payment": "2018-11-16 18:56:21",
        "payment_cycle": 3,
        "payment_method": "PayPal",
        "renewal_amount": "47 USD",
        "validity_period": 31,
        "validity_period_in_month": 1
    }],
    "_links": {
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "user_tarification_plan",
            "title": "user_tarification_plan"
        }
    },
    "_meta": {
        "max_results": 25,
        "page": 1,
        "total": 1
    }
}
```

Fields:

|   **Field**                  |**Type**|**Right**|     **Description**                                                 |
|------------------------------|:------:|:-------:|:--------------------------------------------------------------------|
|*_items*                      |Object  | R       | System Objects, массив объектов типа UserTarificationPlan           |
|*_links*                      |Object  | R       | System Objects                                                      |
|*_meta*                       |Object  | R       | System Objects                                                      |
|*_created*                    |string  | R       | Дата создания записи                                                |
|*_etag*                       |string  | R       | ETag or entity tag                                                  |
|*_id*                         |string  | R       | Уникальный идентификатор записи                                     |
|*_updated*                    |string  | R       | Дата последнего обновления записи                                   |
|*activation_date*             |string  | R       | Дата активации плана                                                |
|*auto_renewal*                |bool    | R/W     | Отображает возможность автообновления поана                         |
|*bonus_measurement*           |number  | R       | Отображает количество бонусных измерений                            |
|*bonus_patient*               |number  | R       | Отображает количество бонусных пациентов для Corporate Plan         |
|*bonus_staff*                 |number  | R       | Отображает количество бонусных Medical Staff для Corporate Plan     |
|*days_left*                   |number  | R       | Отображает оставшееся количество дней использования плана           |
|*last_renewal*                |string  | R       | Дата последнего обновления                                          |
|*next_payment*                |string  | R       | Дата следующего платежа                                             |
|*payment_cycle*               |number  | R/W     | Платежный период                                                    |
|*payment_method*              |string  | R/W     | Способ оплаты                                                       |
|*renewal_amount*              |string  | R       | Стоимость продления плана                                           |
|*validity_period*             |number  | R       | Оплаченый период пользования планом в днях                          |
|*validity_period_in_month*    |number  | R       | Оплаченый период пользования планом в месяцах                       |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/user_tarification_plan ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

Get User Tarification Pln with Tarification Zone

``` bash
http -v GET "https://kolibri.one/api/user_tarification_plan?embedded={\"tarification_zone\":1}" ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_items": [{
        "_created": "2018-10-16 18:34:29",
        "_etag": "5561a98f7d1284e823092fd53d07dab176e93855",
        "_id": 1,
        "_links": {
            "self": {
                "href": "user_tarification_plan/1",
                "title": "User_tarification_plan"
            }
        },
        "_updated": "2018-10-23 13:42:48",
        "activation_date": "2018-10-16 18:56:21",
        "auto_renewal": false,
        "bonus_measurement": 0,
        "bonus_patient": 0,
        "bonus_staff": 0,
        "days_left": 24,
        "last_renewal": "2018-10-16 18:56:21",
        "next_payment": "2018-11-16 18:56:21",
        "payment_cycle": 3,
        "payment_method": "UnionPay",
        "renewal_amount": "47 USD",
        "tarification_zone": {
            "_created": "2018-10-16 18:18:04",
            "_etag": "0ed588dcebd48aca91edc8d30c39fe1a9fbdd57d",
            "_id": 2,
            "_updated": "2018-10-16 18:18:04",
            "available_diseases": {
                "1": {
                    "Risk of pathologies": {
                        "1": {
                            "code": "i21",
                            "id": 51,
                            "name": "ST elevation (STEMI) and non-ST elevation (NSTEMI) myocardial infarction",
                            "value": false
                        },
                        "10": {
                            "code": "i44.5",
                            "id": 60,
                            "name": "Left posterior fascicular block",
                            "value": true
                        },
                        "11": {
                            "code": "r00",
                            "id": 61,
                            "name": "Tachycardia, unspecified",
                            "value": true
                        },
                        "12": {
                            "code": "r00.1",
                            "id": 62,
                            "name": "Bradycardia, unspecified",
                            "value": true
                        },
                        "13": {
                            "code": "i24",
                            "id": 63,
                            "name": "Other acute ischemic heart diseases",
                            "value": true
                        },
                        "14": {
                            "code": "i47.1",
                            "id": 64,
                            "name": "Supraventricular tachycardia",
                            "value": true
                        },
                        "15": {
                            "code": "i45.81",
                            "id": 65,
                            "name": "Long QT syndrome",
                            "value": true
                        },
                        "16": {
                            "code": "i50",
                            "id": 66,
                            "name": "Heart failure",
                            "value": true
                        },
                        "17": {
                            "code": "i48",
                            "id": 67,
                            "name": "Atrial fibrillation and flutter",
                            "value": true
                        },
                        "2": {
                            "code": "r94.31",
                            "id": 52,
                            "name": "Abnormal electrocardiogram",
                            "value": false
                        },
                        "3": {
                            "code": "i51.7",
                            "id": 53,
                            "name": "Cardiomegaly",
                            "value": false
                        },
                        "4": {
                            "code": "i44.0",
                            "id": 54,
                            "name": "Atrioventricular block, first degree",
                            "value": false
                        },
                        "5": {
                            "code": "i44.7",
                            "id": 55,
                            "name": "Left bundle-branch block, unspecified",
                            "value": false
                        },
                        "6": {
                            "code": "i45.6",
                            "id": 56,
                            "name": "Pre-excitation syndrome",
                            "value": false
                        },
                        "7": {
                            "code": "i45.9",
                            "id": 57,
                            "name": "Conduction disorder, unspecified",
                            "value": false
                        },
                        "8": {
                            "code": "i44.4",
                            "id": 58,
                            "name": "Left anterior fascicular block",
                            "value": false
                        },
                        "9": {
                            "code": "i45.1",
                            "id": 59,
                            "name": "Other and unspecified right bundle-branch block",
                            "value": false
                        }
                    }
                }
            },
            "available_tests": {
                "0": {
                    "General parameters": {
                        "0": {
                            "chart_available": true,
                            "id": 1,
                            "name": "Heart rate",
                            "short_name": null,
                            "value": true
                        },
                        "1": {
                            "chart_available": true,
                            "id": 2,
                            "name": "Health index",
                            "short_name": null,
                            "value": true
                        },
                        "2": {
                            "chart_available": true,
                            "id": 3,
                            "name": "Stress index",
                            "short_name": null,
                            "value": true
                        }
                    }
                },
                "1": {
                    "CBC and blood pressure": {
                        "0": {
                            "chart_available": true,
                            "id": 4,
                            "name": "Diastolic blood pressure",
                            "short_name": null,
                            "value": true
                        },
                        "1": {
                            "chart_available": true,
                            "id": 5,
                            "name": "Systolic blood pressure",
                            "short_name": null,
                            "value": true
                        },
                        "2": {
                            "chart_available": true,
                            "id": 6,
                            "name": "Hemoglobin (HGB)",
                            "short_name": null,
                            "value": true
                        }
                    }
                },
                "2": {
                    "Carbohydrate metabolism": {
                        "0": {
                            "chart_available": true,
                            "id": 14,
                            "name": "Blood carbohydrate index (BCI)",
                            "short_name": null,
                            "value": true
                        }
                    }
                },
                "3": {
                    "Electrolytic metabolism": {
                        "0": {
                            "chart_available": true,
                            "id": 7,
                            "name": "Potassium (K)",
                            "short_name": null,
                            "value": true
                        },
                        "1": {
                            "chart_available": true,
                            "id": 8,
                            "name": "Sodium (Na)",
                            "short_name": null,
                            "value": true
                        },
                        "2": {
                            "chart_available": true,
                            "id": 9,
                            "name": "Calcium (Ca)",
                            "short_name": null,
                            "value": true
                        }
                    }
                },
                "4": {
                    "Heart activity": {
                        "0": {
                            "chart_available": true,
                            "id": 15,
                            "name": "RR interval",
                            "short_name": null,
                            "value": true
                        },
                        "1": {
                            "chart_available": true,
                            "id": 16,
                            "name": "P-wave",
                            "short_name": null,
                            "value": true
                        },
                        "10": {
                            "chart_available": true,
                            "id": 25,
                            "name": "QTc interval",
                            "short_name": null,
                            "value": true
                        },
                        "2": {
                            "chart_available": true,
                            "id": 17,
                            "name": "PR segment",
                            "short_name": null,
                            "value": true
                        },
                        "3": {
                            "chart_available": true,
                            "id": 18,
                            "name": "PR interval",
                            "short_name": null,
                            "value": false
                        },
                        "4": {
                            "chart_available": true,
                            "id": 19,
                            "name": "QRS complex",
                            "short_name": null,
                            "value": true
                        },
                        "5": {
                            "chart_available": true,
                            "id": 20,
                            "name": "QT interval",
                            "short_name": null,
                            "value": false
                        },
                        "6": {
                            "chart_available": true,
                            "id": 21,
                            "name": "ST segment",
                            "short_name": null,
                            "value": true
                        },
                        "7": {
                            "chart_available": true,
                            "id": 22,
                            "name": "ST interval",
                            "short_name": null,
                            "value": true
                        },
                        "8": {
                            "chart_available": true,
                            "id": 23,
                            "name": "T-wave",
                            "short_name": null,
                            "value": true
                        },
                        "9": {
                            "chart_available": false,
                            "id": 24,
                            "name": "Morphology of T-wave",
                            "short_name": null,
                            "value": true
                        }
                    }
                },
                "5": {
                    "Heart rate variability (HRV)": {
                        "0": {
                            "chart_available": true,
                            "id": 26,
                            "name": "Index of adequacy of the regulatory processes",
                            "short_name": "ARP index",
                            "value": false
                        },
                        "1": {
                            "chart_available": true,
                            "id": 27,
                            "name": "Autonomic rate index",
                            "short_name": "AR index",
                            "value": false
                        },
                        "10": {
                            "chart_available": true,
                            "id": 36,
                            "name": "Activity of parasympathetic autonomic regulation",
                            "short_name": "RMSSD",
                            "value": false
                        },
                        "11": {
                            "chart_available": true,
                            "id": 37,
                            "name": "The number of cardiac intervals with a difference of more than 50 ms, %",
                            "short_name": "pNN50",
                            "value": false
                        },
                        "12": {
                            "chart_available": true,
                            "id": 38,
                            "name": "Standard deviation of the normal-to-normal intervals",
                            "short_name": "SDNN",
                            "value": false
                        },
                        "13": {
                            "chart_available": true,
                            "id": 39,
                            "name": "Mean RR-interval",
                            "short_name": "MeanRR",
                            "value": false
                        },
                        "14": {
                            "chart_available": true,
                            "id": 40,
                            "name": "Min RR-interval",
                            "short_name": "MinRR",
                            "value": false
                        },
                        "15": {
                            "chart_available": true,
                            "id": 41,
                            "name": "Max RR-interval",
                            "short_name": "MaxRR",
                            "value": false
                        },
                        "2": {
                            "chart_available": true,
                            "id": 28,
                            "name": "Autonomic balance index",
                            "short_name": "AB index",
                            "value": true
                        },
                        "3": {
                            "chart_available": true,
                            "id": 29,
                            "name": "Normalized index of summary effect of regulation",
                            "short_name": "SER index",
                            "value": true
                        },
                        "4": {
                            "chart_available": true,
                            "id": 30,
                            "name": "Conditional index of activity of the sympathetic element of regulation",
                            "short_name": "ASER index",
                            "value": false
                        },
                        "5": {
                            "chart_available": true,
                            "id": 31,
                            "name": "The most probable level of functioning of cardiovascular system",
                            "short_name": "FCS index",
                            "value": false
                        },
                        "6": {
                            "chart_available": true,
                            "id": 32,
                            "name": "Maximum amplitude of regulatory influences",
                            "short_name": "MARI",
                            "value": false
                        },
                        "7": {
                            "chart_available": true,
                            "id": 33,
                            "name": "Triangular interpolation of the normal-to-normal interval of a histogram",
                            "short_name": "TINN",
                            "value": false
                        },
                        "8": {
                            "chart_available": true,
                            "id": 34,
                            "name": "HRV triangular index",
                            "short_name": "HRVti",
                            "value": false
                        },
                        "9": {
                            "chart_available": true,
                            "id": 35,
                            "name": "Deviation of heart rate",
                            "short_name": "sdHR",
                            "value": false
                        }
                    }
                },
                "6": {
                    "Lipid metabolism": {
                        "0": {
                            "chart_available": true,
                            "id": 10,
                            "name": "Triglycerides (TG)",
                            "short_name": null,
                            "value": true
                        },
                        "1": {
                            "chart_available": true,
                            "id": 11,
                            "name": "Low-density lipoproteins (LDL-C)",
                            "short_name": "LDL-C",
                            "value": true
                        },
                        "2": {
                            "chart_available": true,
                            "id": 12,
                            "name": "High-density lipoproteins (HDL-C)",
                            "short_name": "HDL-C",
                            "value": true
                        },
                        "3": {
                            "chart_available": true,
                            "id": 13,
                            "name": "Cholesterol (CHOL)",
                            "short_name": "CHOL",
                            "value": true
                        }
                    }
                }
            },
            "cost_per_month": 16.0,
            "cost_per_patient": 0.0,
            "cost_per_staff": 0.0,
            "cost_per_test": 0.75,
            "count_of_patients": 1,
            "count_of_staff": 0,
            "id": 2,
            "name": "Default tarification zone",
            "plan_description": "It is suitable for people with diabetes type 2",
            "plan_id": 2,
            "plan_name": "Basic",
            "plan_type": "personal",
            "test_for_free": 5
        },
        "validity_period": 31,
        "validity_period_in_month": 1
    }],
    "_links": {
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "user_tarification_plan",
            "title": "user_tarification_plan"
        }
    },
    "_meta": {
        "max_results": 25,
        "page": 1,
        "total": 1
    }
}
```

[Menu](#kolibri-restful-api-manual)

---

##### Update User Tarification Plan

Изменение пересонального плана пользователя.

**Method**: `/api/user_tarification_plan/[id]`

Query parameters:

| **Parameters** |   **Type**   |**Description**               |
|----------------|:------------:|:-----------------------------|
|  *id*          |    number    | User Tarification Plan ID    |

HTTP request

> **PATCH** /api/user_tarification_plan/1

Request body

``` json
{
    "auto_renewal": false,
    "payment_cycle": 3,
    "payment_method": "UnionPay"
}
```

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-16 18:34:29",
    "_etag": "5561a98f7d1284e823092fd53d07dab176e93855",
    "_id": 1,
    "_links": {
        "self": {
            "href": "user_tarification_plan/1",
            "title": "User_tarification_plan"
        }
    },
    "_status": "OK",
    "_updated": "2018-10-23 13:42:48"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v PATCH https://kolibri.one/api/user_tarification_plan/1 ^
payment_method="UnionPay" ^
payment_cycle:=3 ^
auto_renewal:=false ^
If-Match:"f1f7b571ca6c8d4c670c47747aafd193daa669ad" ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Order Plan

Набор API endpoints по преобретению тарифного плана.

Methods:

|                **API Name**                                                      |**HTTP Method**|      **Description**                     |
| ---------------------------------------------------------------------------------|:-------------:|:-----------------------------------------|
| [/api/order_plan/[id]](#read-order-plan)                                         | GET           | Read Order Plan                          |
| [/api/order_plan](#create-order-plan)                                            | POST          | Create Order Plan                        |

[Menu](#kolibri-restful-api-manual)

---

##### Read Order Plan

Получение данных о заказанном тарифном плане.

**Method**: `/api/order_plan/[id]`

Query parameters:

| **Parameters** |   **Type**   |**Description**               |
|----------------|:------------:|:-----------------------------|
|  *id*          |    number    | Order Plan ID                |

HTTP request

> **GET** /api/order_plan/11

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-23 13:59:46",
    "_etag": "feeb069218655cdedb59b33ec5e8e625dc1b1708",
    "_id": 11,
    "_links": {
        "collection": {
            "href": "order_plan",
            "title": "order_plan"
        },
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "order_plan/11",
            "title": "Order_plan"
        }
    },
    "_updated": "2018-10-23 13:59:46",
    "invoice_id": 19,
    "period": 3,
    "plan_id": 2,
    "user_id": 2
}
```

Fields:

|   **Field**                  |**Type**|**Right**|     **Description**                                                 |
|------------------------------|:------:|:-------:|:--------------------------------------------------------------------|
|*_created*                    |string  | R       | Дата создания записи                                                |
|*_etag*                       |string  | R       | ETag or entity tag                                                  |
|*_id*                         |string  | R       | Уникальный идентификатор записи                                     |
|*_updated*                    |string  | R       | Дата последнего обновления записи                                   |
|*invoice_id*                  |number  | R       | Номер сгенирированного invoice для оплаты                           |
|*period*                      |number  | R       | Период заказа в месяцах                                             |
|*plan_id*                     |number  | R       | план ID, PLAN ID                                                    |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/order_plan/11 ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

##### Create Order Plan

Создание заказа на тарифный план.

**Method**: `/api/order_plan`

HTTP request

> **POST** /api/order_plan

Request body

> JSON representation

``` json
{
    "payment_method": "PayPal",
    "period": 3,
    "plan_id": 2
}
```

Fields:

|   **Field**    |   **Type**   |**Right**|  **Description**             |
|----------------|:------------:|:-------:|:-----------------------------|
|*plan_id*       |    number    |W        | план ID, Plan ID             |
|*period*        |    number    |W        | Период заказа в месяцах      |
|*payment_method*|    string    |W        | Способ оплаты                |

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-23 13:59:46",
    "_etag": "feeb069218655cdedb59b33ec5e8e625dc1b1708",
    "_id": 11,
    "_links": {
        "self": {
            "href": "order_plan/11",
            "title": "Order_plan"
        }
    },
    "_status": "OK",
    "_updated": "2018-10-23 13:59:46"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v POST https://kolibri.one/api/order_plan ^
plan_id:=2 ^
period:=3 ^
payment_method="PayPal" ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0.FZ1GHv3CkXodp7dZgBkaBJyLEULwu-trlB84xaypt8Y"
```

[Menu](#kolibri-restful-api-manual)

---

#### Sales

Набор API endpoints для получения доступных скидок при приобретении тарифных планов.

Methods:

|                **API Name**                                                      |**HTTP Method**|      **Description**                     |
| ---------------------------------------------------------------------------------|:-------------:|:-----------------------------------------|
| [/api/plan_sales/[id]](#read-sales)                                                   | GET           | Read Plan Sales                     |
| [/api/plan_sales](#read-sales-collection)                                             | GET           | Read Sales collection               |

[Menu](#kolibri-restful-api-manual)

---

##### Read sales

Получения данных доступных скидок.

**Method**: `/api/plan_sales/[id]`

Query parameters:

| **Parameters** |   **Type**   |**Description**               |
|----------------|:------------:|:-----------------------------|
|  *id*          |    number    | ID записи                    |

HTTP request

> **GET** /api/plan_sales/1

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-16 18:18:40",
    "_etag": "58cc60fdcc8eba8601d48630e882860a61abb972",
    "_id": 1,
    "_links": {
        "collection": {
            "href": "plan_sales",
            "title": "plan_sales"
        },
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "plan_sales/1",
            "title": "Plan_sale"
        }
    },
    "_updated": "2018-10-16 18:18:40",
    "count_month": 1,
    "sale": 0,
    "tarification_zone_id": 1,
}
```

Fields:

|   **Field**                  |**Type**|**Right**|     **Description**                                                 |
|------------------------------|:------:|:-------:|:--------------------------------------------------------------------|
|*_created*                    |string  | R       | Дата создания записи                                                |
|*_etag*                       |string  | R       | ETag or entity tag                                                  |
|*_id*                         |string  | R       | Уникальный идентификатор записи                                     |
|*_updated*                    |string  | R       | Дата последнего обновления записи                                   |
|*count_month*                 |number  | R       | Отображает количество месяцев для которых предоставляется скидка    |
|*sale*                        |number  | R       | Размер скидки                                                       |
|*tarification_zone_id*        |number  | R       | Id плана которому пренадлежит скадка, Tarification Zone             |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/plan_sales/1 ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

##### Read sales collection

Получение коллекции данных доступных скидок.

**Method**: `/api/plan_sales`

HTTP request

> **GET** /api/plan_sales

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_items": [{
        "_created": "2018-10-16 18:18:40",
        "_etag": "58cc60fdcc8eba8601d48630e882860a61abb972",
        "_id": 1,
        "_links": {
            "self": {
                "href": "plan_sales/1",
                "title": "Plan_sale"
            }
        },
        "_updated": "2018-10-16 18:18:40",
        "count_month": 1,
        "sale": 0,
        "tarification_zone_id": 1,
    }, {
        "_created": "2018-10-16 18:18:40",
        "_etag": "034a5e9bfb3b7000a91a1e3ba8a059942f780c30",
        "_id": 2,
        "_links": {
            "self": {
                "href": "plan_sales/2",
                "title": "Plan_sale"
            }
        },
        "_updated": "2018-10-16 18:18:40",
        "count_month": 1,
        "sale": 0,
        "tarification_zone_id": 2,
    }, ],
    "_links": {
        "last": {
            "href": "plan_sales?page=2",
            "title": "last page"
        },
        "next": {
            "href": "plan_sales?page=2",
            "title": "next page"
        },
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "plan_sales",
            "title": "plan_sales"
        }
    },
    "_meta": {
        "max_results": 25,
        "page": 1,
        "total": 36
    }
}
```

Fields:

|   **Field**                  |**Type**|**Right**|     **Description**                                                 |
|------------------------------|:------:|:-------:|:--------------------------------------------------------------------|
|*_items*                      |Object  | R       | System Objects, массив объектов типа PlanSales                      |
|*_links*                      |Object  | R       | System Objects                                                      |
|*_meta*                       |Object  | R       | System Objects                                                      |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/plan_sales ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Tarification Zone

Набор API endpoints для манипуляции над доступными планами системы.

Methods:

|                **API Name**                                                      |**HTTP Method**|      **Description**                     |
| ---------------------------------------------------------------------------------|:-------------:|:-----------------------------------------|
| [/api/plan/[id]](#read-tarification-zone)                                        | GET           | Read Plan                                |
| [/api/plan](#read-tarification-zone-collection)                                  | GET           | Read Plan collection                     |

[Menu](#kolibri-restful-api-manual)

---

##### Read Tarification Zone

Получение данных плана.

**Method**: `/api/plan/[id]`

HTTP request

> **GET** /api/plan/1

Request body

> The request body must be empty.

Query parameters:

| **Parameters** |   **Type**   |**Description**               |
|----------------|:------------:|:-----------------------------|
|  *id*          |    number    | ID записи                    |

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
        "__description_translations__": {
            "en": "It is suitable for people with diabetes type 2",
            "es": "Para personas con diabetes de tipo II",
            "zh": "China"
        },
        "__name_translations__": {
            "en": "Basic",
            "es": "Basico",
            "zh": "China"
        },
        "_created": "2018-11-20 13:17:56",
        "_etag": "3e23ce93d678fa970f3bf854e8336bb63c868597",
        "_id": 1,
        "_links": {
            "self": {
                "href": "plan/1",
                "title": "Plan"
            }
        },
        "_updated": "2018-11-20 13:17:56",
        "active": true,
        "available_diseases": {
            "1": {
                "Risk of pathologies": {
                    "0": {
                        "code": "i21",
                        "id": 51,
                        "name": "ST elevation (STEMI) and non-ST elevation (NSTEMI) myocardial infarction",
                        "value": false
                    },
                    "1": {
                        "code": "r94.31",
                        "id": 52,
                        "name": "Abnormal electrocardiogram",
                        "value": false
                    },
                    "10": {
                        "code": "r00",
                        "id": 61,
                        "name": "Tachycardia, unspecified",
                        "value": true
                    },
                    "11": {
                        "code": "r00.1",
                        "id": 62,
                        "name": "Bradycardia, unspecified",
                        "value": true
                    },
                    "12": {
                        "code": "i24",
                        "id": 63,
                        "name": "Other acute ischemic heart diseases",
                        "value": true
                    },
                    "13": {
                        "code": "i47.1",
                        "id": 64,
                        "name": "Supraventricular tachycardia",
                        "value": true
                    },
                    "14": {
                        "code": "i45.81",
                        "id": 65,
                        "name": "Long QT syndrome",
                        "value": true
                    },
                    "15": {
                        "code": "i50",
                        "id": 66,
                        "name": "Heart failure",
                        "value": true
                    },
                    "16": {
                        "code": "i48",
                        "id": 67,
                        "name": "Atrial fibrillation and flutter",
                        "value": true
                    },
                    "2": {
                        "code": "i51.7",
                        "id": 53,
                        "name": "Cardiomegaly",
                        "value": false
                    },
                    "3": {
                        "code": "i44.0",
                        "id": 54,
                        "name": "Atrioventricular block, first degree",
                        "value": false
                    },
                    "4": {
                        "code": "i44.7",
                        "id": 55,
                        "name": "Left bundle-branch block, unspecified",
                        "value": false
                    },
                    "5": {
                        "code": "i45.6",
                        "id": 56,
                        "name": "Pre-excitation syndrome",
                        "value": false
                    },
                    "6": {
                        "code": "i45.9",
                        "id": 57,
                        "name": "Conduction disorder, unspecified",
                        "value": false
                    },
                    "7": {
                        "code": "i44.4",
                        "id": 58,
                        "name": "Left anterior fascicular block",
                        "value": false
                    },
                    "8": {
                        "code": "i45.1",
                        "id": 59,
                        "name": "Other and unspecified right bundle-branch block",
                        "value": false
                    },
                    "9": {
                        "code": "i44.5",
                        "id": 60,
                        "name": "Left posterior fascicular block",
                        "value": true
                    }
                }
            }
        },
        "available_tests": {
            "0": {
                "General parameters": {
                    "0": {
                        "chart_available": true,
                        "id": 1,
                        "name": "Heart rate",
                        "short_name": null,
                        "value": true
                    },
                    "1": {
                        "chart_available": true,
                        "id": 2,
                        "name": "Health index",
                        "short_name": null,
                        "value": true
                    },
                    "2": {
                        "chart_available": true,
                        "id": 3,
                        "name": "Stress index",
                        "short_name": null,
                        "value": true
                    }
                }
            },
            "1": {
                "CBC and blood pressure": {
                    "0": {
                        "chart_available": true,
                        "id": 4,
                        "name": "Diastolic blood pressure",
                        "short_name": null,
                        "value": true
                    },
                    "1": {
                        "chart_available": true,
                        "id": 5,
                        "name": "Systolic blood pressure",
                        "short_name": null,
                        "value": true
                    },
                    "2": {
                        "chart_available": true,
                        "id": 6,
                        "name": "Hemoglobin (HGB)",
                        "short_name": null,
                        "value": true
                    }
                }
            },
            "2": {
                "Carbohydrate metabolism": {
                    "0": {
                        "chart_available": true,
                        "id": 14,
                        "name": "Blood carbohydrate index (BCI)",
                        "short_name": null,
                        "value": true
                    }
                }
            },
            "3": {
                "Electrolytic metabolism": {
                    "0": {
                        "chart_available": true,
                        "id": 7,
                        "name": "Potassium (K)",
                        "short_name": null,
                        "value": true
                    },
                    "1": {
                        "chart_available": true,
                        "id": 8,
                        "name": "Sodium (Na)",
                        "short_name": null,
                        "value": true
                    },
                    "2": {
                        "chart_available": true,
                        "id": 9,
                        "name": "Calcium (Ca)",
                        "short_name": null,
                        "value": true
                    }
                }
            },
            "4": {
                "Heart activity": {
                    "0": {
                        "chart_available": true,
                        "id": 15,
                        "name": "RR interval",
                        "short_name": null,
                        "value": true
                    },
                    "1": {
                        "chart_available": true,
                        "id": 16,
                        "name": "P-wave",
                        "short_name": null,
                        "value": true
                    },
                    "10": {
                        "chart_available": true,
                        "id": 25,
                        "name": "QTc interval",
                        "short_name": null,
                        "value": true
                    },
                    "2": {
                        "chart_available": true,
                        "id": 17,
                        "name": "PR segment",
                        "short_name": null,
                        "value": true
                    },
                    "3": {
                        "chart_available": true,
                        "id": 18,
                        "name": "PR interval",
                        "short_name": null,
                        "value": false
                    },
                    "4": {
                        "chart_available": true,
                        "id": 19,
                        "name": "QRS complex",
                        "short_name": null,
                        "value": true
                    },
                    "5": {
                        "chart_available": true,
                        "id": 20,
                        "name": "QT interval",
                        "short_name": null,
                        "value": false
                    },
                    "6": {
                        "chart_available": true,
                        "id": 21,
                        "name": "ST segment",
                        "short_name": null,
                        "value": true
                    },
                    "7": {
                        "chart_available": true,
                        "id": 22,
                        "name": "ST interval",
                        "short_name": null,
                        "value": true
                    },
                    "8": {
                        "chart_available": true,
                        "id": 23,
                        "name": "T-wave",
                        "short_name": null,
                        "value": true
                    },
                    "9": {
                        "chart_available": false,
                        "id": 24,
                        "name": "Morphology of T-wave",
                        "short_name": null,
                        "value": true
                    }
                }
            },
            "5": {
                "Heart rate variability (HRV)": {
                    "0": {
                        "chart_available": true,
                        "id": 26,
                        "name": "Index of adequacy of the regulatory processes",
                        "short_name": "ARP index",
                        "value": false
                    },
                    "1": {
                        "chart_available": true,
                        "id": 27,
                        "name": "Autonomic rate index",
                        "short_name": "AR index",
                        "value": false
                    },
                    "10": {
                        "chart_available": true,
                        "id": 36,
                        "name": "Activity of parasympathetic autonomic regulation",
                        "short_name": "RMSSD",
                        "value": false
                    },
                    "11": {
                        "chart_available": true,
                        "id": 37,
                        "name": "The number of cardiac intervals with a difference of more than 50 ms, %",
                        "short_name": "pNN50",
                        "value": false
                    },
                    "12": {
                        "chart_available": true,
                        "id": 38,
                        "name": "Standard deviation of the normal-to-normal intervals",
                        "short_name": "SDNN",
                        "value": false
                    },
                    "13": {
                        "chart_available": true,
                        "id": 39,
                        "name": "Mean RR-interval",
                        "short_name": "MeanRR",
                        "value": false
                    },
                    "14": {
                        "chart_available": true,
                        "id": 40,
                        "name": "Min RR-interval",
                        "short_name": "MinRR",
                        "value": false
                    },
                    "15": {
                        "chart_available": true,
                        "id": 41,
                        "name": "Max RR-interval",
                        "short_name": "MaxRR",
                        "value": false
                    },
                    "2": {
                        "chart_available": true,
                        "id": 28,
                        "name": "Autonomic balance index",
                        "short_name": "AB index",
                        "value": true
                    },
                    "3": {
                        "chart_available": true,
                        "id": 29,
                        "name": "Normalized index of summary effect of regulation",
                        "short_name": "SER index",
                        "value": true
                    },
                    "4": {
                        "chart_available": true,
                        "id": 30,
                        "name": "Conditional index of activity of the sympathetic element of regulation",
                        "short_name": "ASER index",
                        "value": false
                    },
                    "5": {
                        "chart_available": true,
                        "id": 31,
                        "name": "The most probable level of functioning of cardiovascular system",
                        "short_name": "FCS index",
                        "value": false
                    },
                    "6": {
                        "chart_available": true,
                        "id": 32,
                        "name": "Maximum amplitude of regulatory influences",
                        "short_name": "MARI",
                        "value": false
                    },
                    "7": {
                        "chart_available": true,
                        "id": 33,
                        "name": "Triangular interpolation of the normal-to-normal interval of a histogram",
                        "short_name": "TINN",
                        "value": false
                    },
                    "8": {
                        "chart_available": true,
                        "id": 34,
                        "name": "HRV triangular index",
                        "short_name": "HRVti",
                        "value": false
                    },
                    "9": {
                        "chart_available": true,
                        "id": 35,
                        "name": "Deviation of heart rate",
                        "short_name": "sdHR",
                        "value": false
                    }
                }
            },
            "6": {
                "Lipid metabolism": {
                    "0": {
                        "chart_available": true,
                        "id": 10,
                        "name": "Triglycerides (TG)",
                        "short_name": null,
                        "value": true
                    },
                    "1": {
                        "chart_available": true,
                        "id": 11,
                        "name": "Low-density lipoproteins (LDL-C)",
                        "short_name": "LDL-C",
                        "value": true
                    },
                    "2": {
                        "chart_available": true,
                        "id": 12,
                        "name": "High-density lipoproteins (HDL-C)",
                        "short_name": "HDL-C",
                        "value": true
                    },
                    "3": {
                        "chart_available": true,
                        "id": 13,
                        "name": "Cholesterol (CHOL)",
                        "short_name": "CHOL",
                        "value": true
                    }
                }
            }
        },
        "description": "It is suitable for people with diabetes type 2",
        "free_self_patients": 0,
        "free_staff": 0.0,
        "free_tests": 5,
        "name": "Basic",
        "plan_level": 1,
        "plan_type": "personal",
        "price": 16.0,
        "price_per_self_patient": 0.0,
        "price_per_staff": 0,
        "tarification_zone_id": 1,
        "test_price": 0.75
    }
}
```

Fields:

|   **Field**                  |**Type**|**Right**|     **Description**                                                 |
|------------------------------|:------:|:-------:|:--------------------------------------------------------------------|
|*_created*                    |string  | R       | Дата создания записи                                                |
|*_etag*                       |string  | R       | ETag or entity tag                                                  |
|*_id*                         |string  | R       | Уникальный идентификатор записи                                     |
|*_updated*                    |string  | R       | Дата последнего обновления записи                                   |
|*available_diseases*          |Object  | R       | Аcсоциативный массив с доступными Diseases                          |
|*available_tests*             |Object  | R       | Аcсоциативный массив с доступными Parameters                        |
|*active*                      |bool    | R       | Отображает состояние плага                                          |
|*description*                 |string  | R       | Описание плана                                                      |
|*free_self_patients*          |number  | R       | Количество бесплатных пациентов                                     |
|*free_staff*                  |number  | R       | Количество бесплатных Medical Staff                                 |
|*free_tests*                  |number  | R       | Количество бесплатных измерений                                     |
|*name*                        |string  | R       | Название плана                                                      |
|*plan_type*                   |string  | R       | Тип плана                                                           |
|*plan_level*                  |number  | R       | Уровень плана, low=0, medium=1, high=2                              |
|*price*                       |FLOAT   | R       | Стоимость плана за месяц                                            |
|*price_per_self_patient*      |FLOAT   | R       | Стоимость одного платного пациента                                  |
|*price_per_staff*             |FLOAT   | R       | Стоимость одного платного Medical Staff                             |
|*tarification_zone_id*        |number  | R       | ID Тарификационной зоны                                             |
|*test_price*                  |FLOAT   | R       | Стоимость одного платного измерения                                 |

available_diseases:

``` python
available_diseases = {
    "1": {                                          # Порядковый номер категории при отображении
        "Risk of pathologies": {                    # Название категории
            "1": {                                  # Порядковый номер элемента при отображении
                "code": "r00",                      # код элемента
                "id": 61,                           # id элемента
                "name": "Tachycardia, unspecified", # название элемента
                "value": False                      # отображает доступность в данном Плане
            },
            "10": {                                         # Порядковый номер элемента при отображении
                "code": "i44.5",                            # код элемента
                "id": 60,                                   # id элемента
                "name": "Left posterior fascicular block",  # название элемента
                "value": True                               # отображает доступность в данном Плане
            },
        }
    }
}
```

available_tests:

``` python
available_tests = {
    "0": {                                  # Порядковый номер категории при отображении
        "General parameters": {             # Название категории
            "0": {                          # Порядковый номер элемента при отображении
                "chart_available": True,    # отображает доступность при отображении графиков
                "id": 1,                    # id элемента
                "name": "Heart rate",       # название элемента
                "short_name": "HR",         # Сокращенное название элемента
                "value": True               # отображает доступность в данном Плане
            },
            "1": {                          # Порядковый номер элемента при отображении
                "chart_available": False,   # отображает доступность при отображении графиков
                "id": 2,                    # id элемента
                "name": "Health index",     # название элемента
                "short_name": "HI",         # Сокращенное название элемента
                "value": False              # отображает доступность в данном Плане
            },
        }
    }
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/plan/1 ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

##### Read Tarification Zone collection

Получение данных сетки тарифных планов.

**Method**: `/api/plan`

HTTP request

> **GET** /api/tarification_zone

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_items": [{
        "__description_translations__": {
            "en": "It is suitable for people with diabetes type 2",
            "es": "Para personas con diabetes de tipo II",
            "zh": "China"
        },
        "__name_translations__": {
            "en": "Basic",
            "es": "Basico",
            "zh": "China"
        },
        "_created": "2018-11-20 13:17:56",
        "_etag": "3e23ce93d678fa970f3bf854e8336bb63c868597",
        "_id": 1,
        "_links": {
            "self": {
                "href": "plan/1",
                "title": "Plan"
            }
        },
        "_updated": "2018-11-20 13:17:56",
        "active": true,
        "available_diseases": {
            "1": {
                "Risk of pathologies": {
                    "0": {
                        "code": "i21",
                        "id": 51,
                        "name": "ST elevation (STEMI) and non-ST elevation (NSTEMI) myocardial infarction",
                        "value": false
                    },
                    "1": {
                        "code": "r94.31",
                        "id": 52,
                        "name": "Abnormal electrocardiogram",
                        "value": false
                    },
                    "10": {
                        "code": "r00",
                        "id": 61,
                        "name": "Tachycardia, unspecified",
                        "value": true
                    },
                    "11": {
                        "code": "r00.1",
                        "id": 62,
                        "name": "Bradycardia, unspecified",
                        "value": true
                    },
                    "12": {
                        "code": "i24",
                        "id": 63,
                        "name": "Other acute ischemic heart diseases",
                        "value": true
                    },
                    "13": {
                        "code": "i47.1",
                        "id": 64,
                        "name": "Supraventricular tachycardia",
                        "value": true
                    },
                    "14": {
                        "code": "i45.81",
                        "id": 65,
                        "name": "Long QT syndrome",
                        "value": true
                    },
                    "15": {
                        "code": "i50",
                        "id": 66,
                        "name": "Heart failure",
                        "value": true
                    },
                    "16": {
                        "code": "i48",
                        "id": 67,
                        "name": "Atrial fibrillation and flutter",
                        "value": true
                    },
                    "2": {
                        "code": "i51.7",
                        "id": 53,
                        "name": "Cardiomegaly",
                        "value": false
                    },
                    "3": {
                        "code": "i44.0",
                        "id": 54,
                        "name": "Atrioventricular block, first degree",
                        "value": false
                    },
                    "4": {
                        "code": "i44.7",
                        "id": 55,
                        "name": "Left bundle-branch block, unspecified",
                        "value": false
                    },
                    "5": {
                        "code": "i45.6",
                        "id": 56,
                        "name": "Pre-excitation syndrome",
                        "value": false
                    },
                    "6": {
                        "code": "i45.9",
                        "id": 57,
                        "name": "Conduction disorder, unspecified",
                        "value": false
                    },
                    "7": {
                        "code": "i44.4",
                        "id": 58,
                        "name": "Left anterior fascicular block",
                        "value": false
                    },
                    "8": {
                        "code": "i45.1",
                        "id": 59,
                        "name": "Other and unspecified right bundle-branch block",
                        "value": false
                    },
                    "9": {
                        "code": "i44.5",
                        "id": 60,
                        "name": "Left posterior fascicular block",
                        "value": true
                    }
                }
            }
        },
        "available_tests": {
            "0": {
                "General parameters": {
                    "0": {
                        "chart_available": true,
                        "id": 1,
                        "name": "Heart rate",
                        "short_name": null,
                        "value": true
                    },
                    "1": {
                        "chart_available": true,
                        "id": 2,
                        "name": "Health index",
                        "short_name": null,
                        "value": true
                    },
                    "2": {
                        "chart_available": true,
                        "id": 3,
                        "name": "Stress index",
                        "short_name": null,
                        "value": true
                    }
                }
            },
            "1": {
                "CBC and blood pressure": {
                    "0": {
                        "chart_available": true,
                        "id": 4,
                        "name": "Diastolic blood pressure",
                        "short_name": null,
                        "value": true
                    },
                    "1": {
                        "chart_available": true,
                        "id": 5,
                        "name": "Systolic blood pressure",
                        "short_name": null,
                        "value": true
                    },
                    "2": {
                        "chart_available": true,
                        "id": 6,
                        "name": "Hemoglobin (HGB)",
                        "short_name": null,
                        "value": true
                    }
                }
            },
            "2": {
                "Carbohydrate metabolism": {
                    "0": {
                        "chart_available": true,
                        "id": 14,
                        "name": "Blood carbohydrate index (BCI)",
                        "short_name": null,
                        "value": true
                    }
                }
            },
            "3": {
                "Electrolytic metabolism": {
                    "0": {
                        "chart_available": true,
                        "id": 7,
                        "name": "Potassium (K)",
                        "short_name": null,
                        "value": true
                    },
                    "1": {
                        "chart_available": true,
                        "id": 8,
                        "name": "Sodium (Na)",
                        "short_name": null,
                        "value": true
                    },
                    "2": {
                        "chart_available": true,
                        "id": 9,
                        "name": "Calcium (Ca)",
                        "short_name": null,
                        "value": true
                    }
                }
            },
            "4": {
                "Heart activity": {
                    "0": {
                        "chart_available": true,
                        "id": 15,
                        "name": "RR interval",
                        "short_name": null,
                        "value": true
                    },
                    "1": {
                        "chart_available": true,
                        "id": 16,
                        "name": "P-wave",
                        "short_name": null,
                        "value": true
                    },
                    "10": {
                        "chart_available": true,
                        "id": 25,
                        "name": "QTc interval",
                        "short_name": null,
                        "value": true
                    },
                    "2": {
                        "chart_available": true,
                        "id": 17,
                        "name": "PR segment",
                        "short_name": null,
                        "value": true
                    },
                    "3": {
                        "chart_available": true,
                        "id": 18,
                        "name": "PR interval",
                        "short_name": null,
                        "value": false
                    },
                    "4": {
                        "chart_available": true,
                        "id": 19,
                        "name": "QRS complex",
                        "short_name": null,
                        "value": true
                    },
                    "5": {
                        "chart_available": true,
                        "id": 20,
                        "name": "QT interval",
                        "short_name": null,
                        "value": false
                    },
                    "6": {
                        "chart_available": true,
                        "id": 21,
                        "name": "ST segment",
                        "short_name": null,
                        "value": true
                    },
                    "7": {
                        "chart_available": true,
                        "id": 22,
                        "name": "ST interval",
                        "short_name": null,
                        "value": true
                    },
                    "8": {
                        "chart_available": true,
                        "id": 23,
                        "name": "T-wave",
                        "short_name": null,
                        "value": true
                    },
                    "9": {
                        "chart_available": false,
                        "id": 24,
                        "name": "Morphology of T-wave",
                        "short_name": null,
                        "value": true
                    }
                }
            },
            "5": {
                "Heart rate variability (HRV)": {
                    "0": {
                        "chart_available": true,
                        "id": 26,
                        "name": "Index of adequacy of the regulatory processes",
                        "short_name": "ARP index",
                        "value": false
                    },
                    "1": {
                        "chart_available": true,
                        "id": 27,
                        "name": "Autonomic rate index",
                        "short_name": "AR index",
                        "value": false
                    },
                    "10": {
                        "chart_available": true,
                        "id": 36,
                        "name": "Activity of parasympathetic autonomic regulation",
                        "short_name": "RMSSD",
                        "value": false
                    },
                    "11": {
                        "chart_available": true,
                        "id": 37,
                        "name": "The number of cardiac intervals with a difference of more than 50 ms, %",
                        "short_name": "pNN50",
                        "value": false
                    },
                    "12": {
                        "chart_available": true,
                        "id": 38,
                        "name": "Standard deviation of the normal-to-normal intervals",
                        "short_name": "SDNN",
                        "value": false
                    },
                    "13": {
                        "chart_available": true,
                        "id": 39,
                        "name": "Mean RR-interval",
                        "short_name": "MeanRR",
                        "value": false
                    },
                    "14": {
                        "chart_available": true,
                        "id": 40,
                        "name": "Min RR-interval",
                        "short_name": "MinRR",
                        "value": false
                    },
                    "15": {
                        "chart_available": true,
                        "id": 41,
                        "name": "Max RR-interval",
                        "short_name": "MaxRR",
                        "value": false
                    },
                    "2": {
                        "chart_available": true,
                        "id": 28,
                        "name": "Autonomic balance index",
                        "short_name": "AB index",
                        "value": true
                    },
                    "3": {
                        "chart_available": true,
                        "id": 29,
                        "name": "Normalized index of summary effect of regulation",
                        "short_name": "SER index",
                        "value": true
                    },
                    "4": {
                        "chart_available": true,
                        "id": 30,
                        "name": "Conditional index of activity of the sympathetic element of regulation",
                        "short_name": "ASER index",
                        "value": false
                    },
                    "5": {
                        "chart_available": true,
                        "id": 31,
                        "name": "The most probable level of functioning of cardiovascular system",
                        "short_name": "FCS index",
                        "value": false
                    },
                    "6": {
                        "chart_available": true,
                        "id": 32,
                        "name": "Maximum amplitude of regulatory influences",
                        "short_name": "MARI",
                        "value": false
                    },
                    "7": {
                        "chart_available": true,
                        "id": 33,
                        "name": "Triangular interpolation of the normal-to-normal interval of a histogram",
                        "short_name": "TINN",
                        "value": false
                    },
                    "8": {
                        "chart_available": true,
                        "id": 34,
                        "name": "HRV triangular index",
                        "short_name": "HRVti",
                        "value": false
                    },
                    "9": {
                        "chart_available": true,
                        "id": 35,
                        "name": "Deviation of heart rate",
                        "short_name": "sdHR",
                        "value": false
                    }
                }
            },
            "6": {
                "Lipid metabolism": {
                    "0": {
                        "chart_available": true,
                        "id": 10,
                        "name": "Triglycerides (TG)",
                        "short_name": null,
                        "value": true
                    },
                    "1": {
                        "chart_available": true,
                        "id": 11,
                        "name": "Low-density lipoproteins (LDL-C)",
                        "short_name": "LDL-C",
                        "value": true
                    },
                    "2": {
                        "chart_available": true,
                        "id": 12,
                        "name": "High-density lipoproteins (HDL-C)",
                        "short_name": "HDL-C",
                        "value": true
                    },
                    "3": {
                        "chart_available": true,
                        "id": 13,
                        "name": "Cholesterol (CHOL)",
                        "short_name": "CHOL",
                        "value": true
                    }
                }
            }
        },
        "description": "It is suitable for people with diabetes type 2",
        "free_self_patients": 0,
        "free_staff": 0.0,
        "free_tests": 5,
        "name": "Basic",
        "plan_level": 1,
        "plan_type": "personal",
        "price": 16.0,
        "price_per_self_patient": 0.0,
        "price_per_staff": 0,
        "tarification_zone_id": 1,
        "test_price": 0.75
    },
    ...
    ],
    "_links": {
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "plan?where={\"tarification_zone_id\":[1]}",
            "title": "plan"
        }
    },
    "_meta": {
        "max_results": 25,
        "page": 1,
        "total": 6
    }
}
```

Fields:

|   **Field**                  |**Type**|**Right**|     **Description**                                                         |
|------------------------------|:------:|:-------:|:----------------------------------------------------------------------------|
|*_items*                      |Object  | R       | System Objects, массив объектов типа Tarification Zone, в количестве 6 штук |
|*_links*                      |Object  | R       | System Objects                                                              |
|*_meta*                       |Object  | R       | System Objects                                                              |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/plan ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

Read Plans Grid with Plan Sales

``` bash
http -v GET "https://kolibri.one/api/plan?embedded={\"sales\":1}" ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_items": [{
        "__description_translations__": {
            "en": "It is suitable for people with diabetes type 2",
            "es": "Para personas con diabetes de tipo II",
            "zh": "\u5b83\u9002\u7528\u4e8eII\u578b\u7cd6\u5c3f\u75c5\u60a3\u8005"
        },
        "__name_translations__": {
            "en": "Basic",
            "es": "B\u00e1sico",
            "zh": "\u57fa\u7840"
        },
        "_created": "2018-11-20 13:17:56",
        "_etag": "3e23ce93d678fa970f3bf854e8336bb63c868597",
        "_id": 2,
        "_links": {
            "self": {
                "href": "plan/2",
                "title": "Plan"
            }
        },
        "_updated": "2018-11-20 13:17:56",
        "active": true,
        "available_diseases": {
            "1": {
                "Risk of pathologies": {
                    "0": {
                        "code": "i21",
                        "id": 51,
                        "name": "ST elevation (STEMI) and non-ST elevation (NSTEMI) myocardial infarction",
                        "value": false
                    },
                    "1": {
                        "code": "r94.31",
                        "id": 52,
                        "name": "Abnormal electrocardiogram",
                        "value": false
                    },
                    "10": {
                        "code": "r00",
                        "id": 61,
                        "name": "Tachycardia, unspecified",
                        "value": true
                    },
                    "11": {
                        "code": "r00.1",
                        "id": 62,
                        "name": "Bradycardia, unspecified",
                        "value": true
                    },
                    "12": {
                        "code": "i24",
                        "id": 63,
                        "name": "Other acute ischemic heart diseases",
                        "value": true
                    },
                    "13": {
                        "code": "i47.1",
                        "id": 64,
                        "name": "Supraventricular tachycardia",
                        "value": true
                    },
                    "14": {
                        "code": "i45.81",
                        "id": 65,
                        "name": "Long QT syndrome",
                        "value": true
                    },
                    "15": {
                        "code": "i50",
                        "id": 66,
                        "name": "Heart failure",
                        "value": true
                    },
                    "16": {
                        "code": "i48",
                        "id": 67,
                        "name": "Atrial fibrillation and flutter",
                        "value": true
                    },
                    "2": {
                        "code": "i51.7",
                        "id": 53,
                        "name": "Cardiomegaly",
                        "value": false
                    },
                    "3": {
                        "code": "i44.0",
                        "id": 54,
                        "name": "Atrioventricular block, first degree",
                        "value": false
                    },
                    "4": {
                        "code": "i44.7",
                        "id": 55,
                        "name": "Left bundle-branch block, unspecified",
                        "value": false
                    },
                    "5": {
                        "code": "i45.6",
                        "id": 56,
                        "name": "Pre-excitation syndrome",
                        "value": false
                    },
                    "6": {
                        "code": "i45.9",
                        "id": 57,
                        "name": "Conduction disorder, unspecified",
                        "value": false
                    },
                    "7": {
                        "code": "i44.4",
                        "id": 58,
                        "name": "Left anterior fascicular block",
                        "value": false
                    },
                    "8": {
                        "code": "i45.1",
                        "id": 59,
                        "name": "Other and unspecified right bundle-branch block",
                        "value": false
                    },
                    "9": {
                        "code": "i44.5",
                        "id": 60,
                        "name": "Left posterior fascicular block",
                        "value": true
                    }
                }
            }
        },
        "available_tests": {
            "0": {
                "General parameters": {
                    "0": {
                        "chart_available": true,
                        "id": 1,
                        "name": "Heart rate",
                        "short_name": null,
                        "value": true
                    },
                    "1": {
                        "chart_available": true,
                        "id": 2,
                        "name": "Health index",
                        "short_name": null,
                        "value": true
                    },
                    "2": {
                        "chart_available": true,
                        "id": 3,
                        "name": "Stress index",
                        "short_name": null,
                        "value": true
                    }
                }
            },
            "1": {
                "CBC and blood pressure": {
                    "0": {
                        "chart_available": true,
                        "id": 4,
                        "name": "Diastolic blood pressure",
                        "short_name": null,
                        "value": true
                    },
                    "1": {
                        "chart_available": true,
                        "id": 5,
                        "name": "Systolic blood pressure",
                        "short_name": null,
                        "value": true
                    },
                    "2": {
                        "chart_available": true,
                        "id": 6,
                        "name": "Hemoglobin (HGB)",
                        "short_name": null,
                        "value": true
                    }
                }
            },
            "2": {
                "Carbohydrate metabolism": {
                    "0": {
                        "chart_available": true,
                        "id": 14,
                        "name": "Blood carbohydrate index (BCI)",
                        "short_name": null,
                        "value": true
                    }
                }
            },
            "3": {
                "Electrolytic metabolism": {
                    "0": {
                        "chart_available": true,
                        "id": 7,
                        "name": "Potassium (K)",
                        "short_name": null,
                        "value": true
                    },
                    "1": {
                        "chart_available": true,
                        "id": 8,
                        "name": "Sodium (Na)",
                        "short_name": null,
                        "value": true
                    },
                    "2": {
                        "chart_available": true,
                        "id": 9,
                        "name": "Calcium (Ca)",
                        "short_name": null,
                        "value": true
                    }
                }
            },
            "4": {
                "Heart activity": {
                    "0": {
                        "chart_available": true,
                        "id": 15,
                        "name": "RR interval",
                        "short_name": null,
                        "value": true
                    },
                    "1": {
                        "chart_available": true,
                        "id": 16,
                        "name": "P-wave",
                        "short_name": null,
                        "value": true
                    },
                    "10": {
                        "chart_available": true,
                        "id": 25,
                        "name": "QTc interval",
                        "short_name": null,
                        "value": true
                    },
                    "2": {
                        "chart_available": true,
                        "id": 17,
                        "name": "PR segment",
                        "short_name": null,
                        "value": true
                    },
                    "3": {
                        "chart_available": true,
                        "id": 18,
                        "name": "PR interval",
                        "short_name": null,
                        "value": false
                    },
                    "4": {
                        "chart_available": true,
                        "id": 19,
                        "name": "QRS complex",
                        "short_name": null,
                        "value": true
                    },
                    "5": {
                        "chart_available": true,
                        "id": 20,
                        "name": "QT interval",
                        "short_name": null,
                        "value": false
                    },
                    "6": {
                        "chart_available": true,
                        "id": 21,
                        "name": "ST segment",
                        "short_name": null,
                        "value": true
                    },
                    "7": {
                        "chart_available": true,
                        "id": 22,
                        "name": "ST interval",
                        "short_name": null,
                        "value": true
                    },
                    "8": {
                        "chart_available": true,
                        "id": 23,
                        "name": "T-wave",
                        "short_name": null,
                        "value": true
                    },
                    "9": {
                        "chart_available": false,
                        "id": 24,
                        "name": "Morphology of T-wave",
                        "short_name": null,
                        "value": true
                    }
                }
            },
            "5": {
                "Heart rate variability (HRV)": {
                    "0": {
                        "chart_available": true,
                        "id": 26,
                        "name": "Index of adequacy of the regulatory processes",
                        "short_name": "ARP index",
                        "value": false
                    },
                    "1": {
                        "chart_available": true,
                        "id": 27,
                        "name": "Autonomic rate index",
                        "short_name": "AR index",
                        "value": false
                    },
                    "10": {
                        "chart_available": true,
                        "id": 36,
                        "name": "Activity of parasympathetic autonomic regulation",
                        "short_name": "RMSSD",
                        "value": false
                    },
                    "11": {
                        "chart_available": true,
                        "id": 37,
                        "name": "The number of cardiac intervals with a difference of more than 50 ms, %",
                        "short_name": "pNN50",
                        "value": false
                    },
                    "12": {
                        "chart_available": true,
                        "id": 38,
                        "name": "Standard deviation of the normal-to-normal intervals",
                        "short_name": "SDNN",
                        "value": false
                    },
                    "13": {
                        "chart_available": true,
                        "id": 39,
                        "name": "Mean RR-interval",
                        "short_name": "MeanRR",
                        "value": false
                    },
                    "14": {
                        "chart_available": true,
                        "id": 40,
                        "name": "Min RR-interval",
                        "short_name": "MinRR",
                        "value": false
                    },
                    "15": {
                        "chart_available": true,
                        "id": 41,
                        "name": "Max RR-interval",
                        "short_name": "MaxRR",
                        "value": false
                    },
                    "2": {
                        "chart_available": true,
                        "id": 28,
                        "name": "Autonomic balance index",
                        "short_name": "AB index",
                        "value": true
                    },
                    "3": {
                        "chart_available": true,
                        "id": 29,
                        "name": "Normalized index of summary effect of regulation",
                        "short_name": "SER index",
                        "value": true
                    },
                    "4": {
                        "chart_available": true,
                        "id": 30,
                        "name": "Conditional index of activity of the sympathetic element of regulation",
                        "short_name": "ASER index",
                        "value": false
                    },
                    "5": {
                        "chart_available": true,
                        "id": 31,
                        "name": "The most probable level of functioning of cardiovascular system",
                        "short_name": "FCS index",
                        "value": false
                    },
                    "6": {
                        "chart_available": true,
                        "id": 32,
                        "name": "Maximum amplitude of regulatory influences",
                        "short_name": "MARI",
                        "value": false
                    },
                    "7": {
                        "chart_available": true,
                        "id": 33,
                        "name": "Triangular interpolation of the normal-to-normal interval of a histogram",
                        "short_name": "TINN",
                        "value": false
                    },
                    "8": {
                        "chart_available": true,
                        "id": 34,
                        "name": "HRV triangular index",
                        "short_name": "HRVti",
                        "value": false
                    },
                    "9": {
                        "chart_available": true,
                        "id": 35,
                        "name": "Deviation of heart rate",
                        "short_name": "sdHR",
                        "value": false
                    }
                }
            },
            "6": {
                "Lipid metabolism": {
                    "0": {
                        "chart_available": true,
                        "id": 10,
                        "name": "Triglycerides (TG)",
                        "short_name": null,
                        "value": true
                    },
                    "1": {
                        "chart_available": true,
                        "id": 11,
                        "name": "Low-density lipoproteins (LDL-C)",
                        "short_name": "LDL-C",
                        "value": true
                    },
                    "2": {
                        "chart_available": true,
                        "id": 12,
                        "name": "High-density lipoproteins (HDL-C)",
                        "short_name": "HDL-C",
                        "value": true
                    },
                    "3": {
                        "chart_available": true,
                        "id": 13,
                        "name": "Cholesterol (CHOL)",
                        "short_name": "CHOL",
                        "value": true
                    }
                }
            }
        },
        "description": "It is suitable for people with diabetes type 2",
        "free_self_patients": 0,
        "free_staff": 0.0,
        "free_tests": 5,
        "name": "Basic",
        "plan_level": 1,
        "plan_type": "personal",
        "price": 16.0,
        "price_per_self_patient": 0.0,
        "price_per_staff": 0,
        "sales": [{
            "_created": "2018-11-20 13:18:30",
            "_etag": "a5266f71203e15df8c7175982105b532f5813c3d",
            "_id": 7,
            "_updated": "2018-11-20 13:18:30",
            "count_month": 1,
            "plan_id": 2,
            "sale": 0.0
        }, {
            "_created": "2018-11-20 13:18:30",
            "_etag": "e1160c807aeb1dcd3e2056f305cc4d454b423350",
            "_id": 8,
            "_updated": "2018-11-20 13:18:30",
            "count_month": 3,
            "plan_id": 2,
            "sale": 3.0
        }, {
            "_created": "2018-11-20 13:18:30",
            "_etag": "12a385c94047970c724457a9997ebd97e13b833e",
            "_id": 9,
            "_updated": "2018-11-20 13:18:30",
            "count_month": 6,
            "plan_id": 2,
            "sale": 5.0
        }, {
            "_created": "2018-11-20 13:18:30",
            "_etag": "6af5acedb12923ba371301bbcf4594800fad5cce",
            "_id": 10,
            "_updated": "2018-11-20 13:18:30",
            "count_month": 12,
            "plan_id": 2,
            "sale": 7.0
        }, {
            "_created": "2018-11-20 13:18:30",
            "_etag": "30d80afc6bf0bf169e7173fe3b10e1d18cc464e3",
            "_id": 11,
            "_updated": "2018-11-20 13:18:30",
            "count_month": 24,
            "plan_id": 2,
            "sale": 9.0
        }, {
            "_created": "2018-11-20 13:18:30",
            "_etag": "2d2eab2c869f5c4dff6c580135809c72254b2d62",
            "_id": 12,
            "_updated": "2018-11-20 13:18:30",
            "count_month": 36,
            "plan_id": 2,
            "sale": 11.0
        }],
        "tarification_zone_id": 1,
        "test_price": 0.75
    }, ],
    "_links": {
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "plan?where={\"tarification_zone_id\":[1]}",
            "title": "plan"
        }
    },
    "_meta": {
        "max_results": 25,
        "page": 1,
        "total": 6
    }
}
```

[Menu](#kolibri-restful-api-manual)

---

### Tests

Набор API endpoints для манипуляции над проведенными измерениями.

Methods:

|                **API Name**                                                           |**HTTP Method**|      **Description**                     |
| --------------------------------------------------------------------------------------|:-------------:|:-----------------------------------------|
| [/api/measurements/[id]](#read-test)                                                  | GET           | Read Test                                |
| [/api/measurements/[id]](#update-test)                                                | PATCH         | Update Test                              |
| [/api/measurements](#read-test-collection)                                            | GET           | Read test collection                     |
| [/api/measurements](#read-latest-test)                                                | GET           | Read latest test                         |
| [/api/measurements/[id]](#read-ecg)                                                   | GET           | Read ECG                                 |
| [/api/measurements/dynamic](#read-parameters)                                         | POST          | Read Dynamic Parameters                  |
| [/api/measurement/[int:measurement_id]/print](#generate-pdf-test)                     | GET           | Generate PDF Test                        |
| [/api/measurements/dynamic/print](#dynamic-parameters-print)                          | GET           | Dynamic Parameters print                 |
| [/api/measurements/dynamic/send](#send-dynamic-parameters-via-email)                  | GET           | Send Dynamic Parameters via email        |
| [/api/measurement/[int:measurement_id]/send](#send-test-via-email)                    | GET           | Send test via email                      |
| [/api/measurements/available/parameters/[int:patient_id]](#test-available-parameters) | GET           | Test available parameters                |
| [/api/upload-measurements](#upload-measurements-to-db)                                | POST          | Upload measurements to DB                |
| [/api/measurements/upload](#upload-measurements-from-mobile-app)                      | POST          | Upload measurements from mobile App      |

[Menu](#kolibri-restful-api-manual)

---

#### Read Test

Получение данных измерения.

**Method**: `/api/measurements/[id]`

Query parameters:

| **Parameters** |   **Type**   |**Format**                                                                  |**Description**                  |
|----------------|:------------:|:---------------------------------------------------------------------------|:--------------------------------|
| *id*           |    string    |                                                                            | ID записи                       |
| *embedded*     |    string    | embedded={\"measurements_parameters\":true, \"measurement_diseases\":true} | Включить в ответ ресурсы        |

HTTP request

> **GET** api/measurements/268?embedded={"measurements_parameters":true, "measurement_diseases":true}

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-22 15:40:00",
    "_etag": "008d8c713580e0d0d75099e4afc99b9bcadaed12",
    "_id": 268,
    "_links": {
        "collection": {
            "href": "measurements",
            "title": "measurements"
        },
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "measurements/268",
            "title": "Measurement"
        }
    },
    "_patient_id": 1,
    "_updated": "2018-10-24 09:17:26",
    "author_status": "Pamela Lynch",
    "available_parametrs": {
        "available_count": 25,
        "total": 41
    },
    "count_of_all_diseases": 6,
    "count_of_diseases": 1,
    "count_of_findings": 7,
    "executor": "Patric Burton",
    "measurement_diseases": {
        "diseases": {
            "1": {
                "Risk of pathologies": {
                    "11": {
                        "code": "r00",
                        "handbook_link": "https://example.com/",
                        "name": "Tachycardia, unspecified",
                        "threshold": 75,
                        "value": 79.0
                    }
                }
            }
        },
        "findings": {
            "0": {
                "ECG findings": {
                    "1": {
                        "code": "1.12",
                        "handbook_link": "https://example.com/",
                        "measurement_method": "Simplified Novacode Code",
                        "name": "Q wave MI; major Q waves with or without ST-T abnormalities",
                        "threshold": 66,
                        "value": 68.0
                    },
                    "17": {
                        "code": "6.5",
                        "handbook_link": "https://example.com/",
                        "measurement_method": "Simplified Novacode Code",
                        "name": "Short P-R interval",
                        "threshold": 66,
                        "value": 67.0
                    },
                    "18": {
                        "code": "6.6",
                        "handbook_link": "https://example.com/",
                        "measurement_method": "Simplified Novacode Code",
                        "name": "Intermittent aberrant atrioventricular conduction",
                        "threshold": 67,
                        "value": 70.0
                    },
                    "26": {
                        "code": "9.2",
                        "handbook_link": "https://example.com/",
                        "measurement_method": "Simplified Novacode Code",
                        "name": "Infarction/Ischemia",
                        "threshold": 66,
                        "value": 69.0
                    },
                    "3": {
                        "code": "1.22",
                        "handbook_link": "https://example.com/",
                        "measurement_method": "Simplified Novacode Code",
                        "name": "Possible Q wave MI; moderate Q waves without ST-T abnormalities",
                        "threshold": 66,
                        "value": 69.0
                    },
                    "31": {
                        "code": "2.1",
                        "handbook_link": "https://example.com/",
                        "measurement_method": "Simplified Minnesota Code",
                        "name": "First-degree AV block (AVB1)",
                        "threshold": 66,
                        "value": 67.0
                    },
                    "46": {
                        "code": "5.5",
                        "handbook_link": "https://example.com/",
                        "measurement_method": "Simplified Minnesota Code",
                        "name": "ST abnormalities without Q waves",
                        "threshold": 66,
                        "value": 66.0
                    }
                }
            }
        }
    },
    "measurements_parameters": {
        "0": {
            "General parameters": {
                "0": {
                    "_id": 1,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": false,
                    "name": "Heart rate",
                    "norm_max": 90.0,
                    "norm_min": 60.0,
                    "reliability": 98.0,
                    "short_name": null,
                    "threshold": 90,
                    "units": "bpm",
                    "value": 75.0
                },
                "1": {
                    "_id": 2,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": false,
                    "name": "Health index",
                    "norm_max": 2.0,
                    "norm_min": 0.0,
                    "reliability": 93.0,
                    "short_name": null,
                    "threshold": 90,
                    "units": "",
                    "value": 2.0
                },
                "2": {
                    "_id": 3,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": false,
                    "name": "Stress index",
                    "norm_max": 220.0,
                    "norm_min": 60.0,
                    "reliability": 94.0,
                    "short_name": null,
                    "threshold": 90,
                    "units": "",
                    "value": 96.7
                }
            }
        },
        "1": {
            "CBC and blood pressure": {
                "0": {
                    "_id": 4,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": false,
                    "name": "Diastolic blood pressure",
                    "norm_max": 80.0,
                    "norm_min": 70.0,
                    "reliability": 40.0,
                    "short_name": null,
                    "threshold": 60,
                    "units": "mmHg",
                    "value": 72.0
                },
                "1": {
                    "_id": 5,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": true,
                    "name": "Systolic blood pressure",
                    "norm_max": 130.0,
                    "norm_min": 120.0,
                    "reliability": 60.0,
                    "short_name": null,
                    "threshold": 60,
                    "units": "mmHg",
                    "value": 95.0
                },
                "2": {
                    "_id": 6,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": false,
                    "name": "Hemoglobin (HGB)",
                    "norm_max": 175.0,
                    "norm_min": 120.0,
                    "reliability": 38.0,
                    "short_name": null,
                    "threshold": 60,
                    "units": "g/l",
                    "value": 158.0
                }
            }
        },
        "2": {
            "Carbohydrate metabolism": {
                "0": {
                    "_id": 14,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": true,
                    "name": "Blood carbohydrate index (BCI)",
                    "norm_max": 76.8,
                    "norm_min": 55.2,
                    "reliability": 32.0,
                    "short_name": null,
                    "threshold": 60,
                    "units": "",
                    "value": 3.0
                }
            }
        },
        "3": {
            "Electrolytic metabolism": {
                "0": {
                    "_id": 7,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": false,
                    "name": "Potassium (K)",
                    "norm_max": 4.5,
                    "norm_min": 3.5,
                    "reliability": 36.0,
                    "short_name": null,
                    "threshold": 60,
                    "units": "mmol/l",
                    "value": 4.0
                },
                "1": {
                    "_id": 8,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": false,
                    "name": "Sodium (Na)",
                    "norm_max": 145.0,
                    "norm_min": 136.0,
                    "reliability": 44.0,
                    "short_name": null,
                    "threshold": 60,
                    "units": "mmol/l",
                    "value": 143.0
                },
                "2": {
                    "_id": 9,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": true,
                    "name": "Calcium (Ca)",
                    "norm_max": 3.0,
                    "norm_min": 2.25,
                    "reliability": 42.0,
                    "short_name": null,
                    "threshold": 60,
                    "units": "mmol/l",
                    "value": 2.0
                }
            }
        },
        "4": {
            "Heart activity": {
                "0": {
                    "_id": 15,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": false,
                    "name": "RR interval",
                    "norm_max": 1200.0,
                    "norm_min": 600.0,
                    "reliability": 90.0,
                    "short_name": null,
                    "threshold": 90,
                    "units": "ms",
                    "value": 895.0
                },
                "1": {
                    "_id": 16,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": false,
                    "name": "P-wave",
                    "norm_max": 90.0,
                    "norm_min": 70.0,
                    "reliability": 95.0,
                    "short_name": null,
                    "threshold": 90,
                    "units": "ms",
                    "value": 74.0
                },
                "10": {
                    "_id": 25,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": true,
                    "name": "QTc interval",
                    "norm_max": 440.0,
                    "norm_min": 350.0,
                    "reliability": 93.0,
                    "short_name": null,
                    "threshold": 90,
                    "units": "ms",
                    "value": 308.0
                },
                "2": {
                    "_id": 17,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": true,
                    "name": "PR segment",
                    "norm_max": 120.0,
                    "norm_min": 50.0,
                    "reliability": 98.0,
                    "short_name": null,
                    "threshold": 90,
                    "units": "ms",
                    "value": 41.0
                },
                "4": {
                    "_id": 19,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": false,
                    "name": "QRS complex",
                    "norm_max": 100.0,
                    "norm_min": 65.0,
                    "reliability": 90.0,
                    "short_name": null,
                    "threshold": 90,
                    "units": "ms",
                    "value": 70.0
                },
                "6": {
                    "_id": 21,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": true,
                    "name": "ST segment",
                    "norm_max": 120.0,
                    "norm_min": 80.0,
                    "reliability": 95.0,
                    "short_name": null,
                    "threshold": 90,
                    "units": "ms",
                    "value": 124.0
                },
                "7": {
                    "_id": 22,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": true,
                    "name": "ST interval",
                    "norm_max": 320.0,
                    "norm_min": 270.0,
                    "reliability": 92.0,
                    "short_name": null,
                    "threshold": 90,
                    "units": "ms",
                    "value": 256.0
                },
                "8": {
                    "_id": 23,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": true,
                    "name": "T-wave",
                    "norm_max": 160.0,
                    "norm_min": 130.0,
                    "reliability": 96.0,
                    "short_name": null,
                    "threshold": 90,
                    "units": "ms",
                    "value": 122.0
                },
                "9": {
                    "_id": 24,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": false,
                    "name": "Morphology of T-wave",
                    "norm_max": null,
                    "norm_min": "Normal",
                    "reliability": 92.0,
                    "short_name": null,
                    "threshold": 90,
                    "units": "",
                    "value": "Normal"
                }
            }
        },
        "5": {
            "Heart rate variability (HRV)": {
                "2": {
                    "_id": 28,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": false,
                    "name": "Autonomic balance index",
                    "norm_max": null,
                    "norm_min": null,
                    "reliability": 96.0,
                    "short_name": "AB index",
                    "threshold": 90,
                    "units": null,
                    "value": 172.4
                },
                "3": {
                    "_id": 29,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": false,
                    "name": "Normalized index of summary effect of regulation",
                    "norm_max": null,
                    "norm_min": null,
                    "reliability": 98.0,
                    "short_name": "SER index",
                    "threshold": 90,
                    "units": null,
                    "value": 4.9
                }
            }
        },
        "6": {
            "Lipid metabolism": {
                "0": {
                    "_id": 10,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": true,
                    "name": "Triglycerides (TG)",
                    "norm_max": 3.29,
                    "norm_min": 0.65,
                    "reliability": 36.0,
                    "short_name": null,
                    "threshold": 60,
                    "units": "mmol/l",
                    "value": 6.0
                },
                "1": {
                    "_id": 11,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": true,
                    "name": "Low-density lipoproteins (LDL-C)",
                    "norm_max": 5.44,
                    "norm_min": 2.15,
                    "reliability": 42.0,
                    "short_name": "LDL-C",
                    "threshold": 60,
                    "units": "mmol/l",
                    "value": 2.0
                },
                "2": {
                    "_id": 12,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": false,
                    "name": "High-density lipoproteins (HDL-C)",
                    "norm_max": 1.91,
                    "norm_min": 0.78,
                    "reliability": 33.0,
                    "short_name": "HDL-C",
                    "threshold": 60,
                    "units": "mmol/l",
                    "value": 1.0
                },
                "3": {
                    "_id": 13,
                    "handbook_link": "https://example.com/",
                    "is_out_of_norms": false,
                    "name": "Cholesterol (CHOL)",
                    "norm_max": 7.15,
                    "norm_min": 4.12,
                    "reliability": 41.0,
                    "short_name": "CHOL",
                    "threshold": 60,
                    "units": "mmol/l",
                    "value": 5.0
                }
            }
        }
    },
    "note": null,
    "num": 249,
    "remote_viewed": true,
    "responsible": "Patric Burton",
    "sourcesignal_noisestd_extra": 0.0,
    "sourcesignal_noisestd_reliability": 100.0,
    "sourcesignal_noisestd_value": 7.0,
    "sourcesignal_usefulpercentage_extra": 0.0,
    "sourcesignal_usefulpercentage_reliability": 100.0,
    "sourcesignal_usefulpercentage_value": 100.0,
    "status_text": "Repeat test, many extraneous noises.",
    "succeeded": true,
    "timestamp": "2018-10-22 15:40:00",
    "timezone": "+0300",
    "viewed": true
}
```

Fields:

|   **Field**                                |**Type**|**Right**|     **Description**                                                 |
|--------------------------------------------|:------:|:-------:|:--------------------------------------------------------------------|
|*_created*                                  |string  | R       | Дата создания записи                                                |
|*_etag*                                     |string  | R       | ETag or entity tag                                                  |
|*_id*                                       |string  | R       | Уникальный идентификатор записи                                     |
|*_updated*                                  |string  | R       | Дата последнего обновления записи                                   |
|*_patient_id*                               |number  | R       | ID пациента, Patient._id                                            |
|*author_status*                             |string  | R       | Автор статуса                                                       |
|*available_parametrs*                       |Object  | R       | Количество доступных параметров согласно плану пользователя         |
|*count_of_all_diseases*                     |number  | R       | Количество обнаруженных diseases в измерении                        |
|*count_of_diseases*                         |number  | R       | Количество отображаемых diseases согласно плану пользователя        |
|*count_of_findings*                         |number  | R       | Количество отображаемых findings                                    |
|*executor*                                  |string  | R       | Автор проведенного измерения                                        |
|*measurement_diseases*                      |Object  | R       | Асоциативный массив обнаруженных diseases и findings                |
|*measurements_parameters*                   |Object  | R       | Асоциативный массив параметров                                      |
|*note*                                      |string  | R/W     | Примечание к измерению                                              |
|*num*                                       |number  | R       | Порядковый номер измерения для конкретного пользователя (пациента)  |
|*remote_viewed*                             |bool    | R/W     | Отображает просмотр удаленным доктором                              |
|*responsible*                               |string  | R       | ответственный за измерение                                          |
|*sourcesignal_noisestd_extra*               |number  | R       | Шум источника сигнала                                               |
|*sourcesignal_noisestd_reliability*         |number  | R       | Уровень шума источника сигнала                                      |
|*sourcesignal_noisestd_value*               |number  | R       | Значение шума источника сигнала                                     |
|*sourcesignal_usefulpercentage_extra*       |number  | R       |                                                                     |
|*sourcesignal_usefulpercentage_reliability* |number  | R       |                                                                     |
|*sourcesignal_usefulpercentage_value*       |number  | R       |                                                                     |
|*status_text*                               |string  | R/W     | Значение статуса установленный удаленным доктором                   |
|*succeeded*                                 |bool    | R       | Отображает успещность проведенного измерения                        |
|*timestamp*                                 |string  | R       | Дата проведения измерения                                           |
|*timezone*                                  |string  | R       | Временная зона проведения измерения                                 |
|*viewed*                                    |bool    | R/W     | Отображает значение о просмотре измерения                           |

available_parametrs:

``` python
available_parametrs = {
    "available_count": 25,  # Количество доступных параметров в данном измерении
    "total": 41             # Количество параметров рассчитываемых системой
}
```

measurement_diseases:

``` python
measurement_diseases = {
    "diseases": {                                               # Тип элементов
        "1": {                                                  # Индекс очередности отображения категории
            "Risk of pathologies": {                            # Название категории
                "11": {                                         # Индекс очередности отображения элемента
                    "code": "r00",                              # Код элемента
                    "handbook_link": "https://example.com/",    # Ссылка на описание элемента
                    "name": "Tachycardia, unspecified",         # Название элемента
                    "threshold": 75,                            # Допустимая граница значения элемента в %
                    "value": 79.0                               # Значение элемента
                }
            }
        }
    },
    "findings": {                                                                           # Тип элементов
        "0": {                                                                              # Индекс очередности отображения категории
            "ECG findings": {                                                               # Название категории
                "1": {                                                                      # Индекс очередности отображения элемента
                    "code": "1.12",                                                         # Код элемента
                    "handbook_link": "https://example.com/",                                # Ссылка на описание элемента
                    "measurement_method": "Simplified Novacode Code",                       # метод элемента
                    "name": "Q wave MI; major Q waves with or without ST-T abnormalities",  # Название элемента
                    "threshold": 66,                                                        # Допустимая граница значения элемента в %
                    "value": 68.0                                                           # Значение элемента
                },
                "17": {                                                                     # Индекс очередности отображения элемента
                    "code": "6.5",                                                          # Код элемента
                    "handbook_link": "https://example.com/",                                # Ссылка на описание элемента
                    "measurement_method": "Simplified Novacode Code",                       # метод элемента
                    "name": "Short P-R interval",                                           # Название элемента
                    "threshold": 66,                                                        # Допустимая граница значения элемента в %
                    "value": 67.0                                                           # Значение элемента
                }
            }
        }
    }
}
```

measurements_parameters:

``` python
measurements_parameters = {
    "0": {                                                  # Индекс очередности отображения категории
        "General parameters": {                             # Название категории
            "0": {                                          # Индекс очередности отображения элемента
                "_id": 1,                                   # ID элемента
                "handbook_link": "https://example.com/",    # Ссылка на описание элемента
                "is_out_of_norms": False,                   # Выходит ли значение элемента за границы допустимых норм
                "name": "Heart rate",                       # Название элемента
                "norm_min": 60.0,                           # Норма MIN
                "norm_max": 90.0,                           # Норма MAX
                "reliability": 98.0,                        # Достоверность
                "short_name": "HR",                         # Сокращенное название элемента
                "threshold": 90,                            # Допустимая граница значения элемента в %
                "units": "bpm",                             # Единица измерения
                "value": 75.0                               # Значение элемента
            },
            "1": {                                          # Индекс очередности отображения элемента
                "_id": 2,                                   # ID элемента
                "handbook_link": "https://example.com/",    # Ссылка на описание элемента
                "is_out_of_norms": False,                   # Выходит ли значение элемента за границы допустимых норм
                "name": "Health index",                     # Название элемента
                "norm_min": 0.0,                            # Норма MIN
                "norm_max": 2.0,                            # Норма MAX
                "reliability": 93.0,                        # Достоверность
                "short_name": None,                         # Сокращенное название элемента
                "threshold": 90,                            # Допустимая граница значения элемента в %
                "units": "",                                # Единица измерения
                "value": 2.0                                # Значение элемента
            }
        }
    },
    "1": {                                                  # Индекс очередности отображения категории
        "CBC and blood pressure": {                         # Название категории
            "0": {                                          # Индекс очередности отображения элемента
                "_id": 4,                                   # ID элемента
                "handbook_link": "https://example.com/",    # Ссылка на описание элемента
                "is_out_of_norms": False,                   # Выходит ли значение элемента за границы допустимых норм
                "name": "Diastolic blood pressure",         # Название элемента
                "norm_min": 70.0,                           # Норма MIN
                "norm_max": 80.0,                           # Норма MAX
                "reliability": 40.0,                        # Достоверность
                "short_name": None,                         # Сокращенное название элемента
                "threshold": 60,                            # Допустимая граница значения элемента в %
                "units": "mmHg",                            # Единица измерения
                "value": 72.0                               # Значение элемента
            },
            "1": {                                          # Индекс очередности отображения элемента
                "_id": 5,                                   # ID элемента
                "handbook_link": "https://example.com/",    # Ссылка на описание элемента
                "is_out_of_norms": True,                    # Выходит ли значение элемента за границы допустимых норм
                "name": "Systolic blood pressure",          # Название элемента
                "norm_min": 120.0,                          # Норма MIN
                "norm_max": 130.0,                          # Норма MAX
                "reliability": 60.0,                        # Достоверность
                "short_name": None,                         # Сокращенное название элемента
                "threshold": 60,                            # Допустимая граница значения элемента в %
                "units": "mmHg",                            # Единица измерения
                "value": 95.0                               # Значение элемента
            }
        }
    }
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET "https://kolibri.one/api/measurements/268?embedded={\"measurements_parameters\":true, \"measurement_diseases\":true}" ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Update Test

Изменение данных измерения.

**Method**: `/api/measurements/[id]`

| **Parameters** |   **Type**   |**Description**                  |
|----------------|:------------:|:--------------------------------|
| *id*           |    string    | ID записи                       |

HTTP request

> **PATCH** /api/measurements/266

HTTP request header

> IF-Match:"d4d9f0f7afe5a1bd87f135ac804f0c5d024a0d05"

Request body

> JSON representation

```json
{
    "note": "Text",
    "remote_viewed": true,
    "status_text": 2,
    "viewed": true
}
```

Response body

If successful, the response body contains data with the following structure:

> JSON representation

```json
{
    "_created": "2018-10-22 00:00:00",
    "_etag": "b5f0ff260b68d9aae8be9a9215980bd143021a77",
    "_id": 266,
    "_links": {
        "self": {
            "href": "measurements/266",
            "title": "Measurement"
        }
    },
    "_status": "OK",
    "_updated": "2018-10-24 23:36:40"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

Set Activation Code

``` bash
http -v PATCH https://kolibri.one/api/measurements/266 ^
remote_viewed:=true ^
viewed:=true ^
status_text:=2 ^
note="Text" ^
IF-Match:"d427fc3af3115bc3fee9d366c4c8f96de9c42719" ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Read test collection

Получение коллекции данных измерений.

**Method**: `/api/measurements`

Для получения коллекции данных измерений из аккаунта Doctor или MedicalStaff,
query parameters необходимо дополнять следующей конструкцией.

> where=_patient_id==[patient_id]

Query parameters:

| **Parameters** |   **Type**   |**Description**         |
|----------------|:------------:|:-----------------------|
|  *sort*        |    string    |?sort=[('_created',-1)] |

Сортировка выборки по дате создания записи в обратном порядке.

HTTP request

> **GET** /api/measurements?sort=[("_created", -1)]&where=_patient_id==6

HTTP request

> **GET** api/measurements?sort=[("_created", -1)]

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_items": [{
        "_created": "2018-08-01 00:00:00",
        "_etag": "39b5ef59a7f1906f2963be4cd3acdf08c767c946",
        "_id": 20,
        "_links": {
            "self": {
                "href": "measurements/20",
                "title": "Measurement"
            }
        },
        "_patient_id": 1,
        "_updated": "2018-10-22 10:01:47",
        "author_status": null,
        "available_parametrs": {
            "available_count": 25,
            "total": 41
        },
        "count_of_diseases": 2,
        "count_of_findings": 7,
        "executor": "Patric Burton",
        "note": null,
        "num": 1,
        "remote_viewed": false,
        "responsible": "Patric Burton",
        "sourcesignal_noisestd_extra": 0.0,
        "sourcesignal_noisestd_reliability": 100.0,
        "sourcesignal_noisestd_value": 24.0,
        "sourcesignal_usefulpercentage_extra": 0.0,
        "sourcesignal_usefulpercentage_reliability": 100.0,
        "sourcesignal_usefulpercentage_value": 91.0,
        "status_text": null,
        "succeeded": false,
        "timestamp": "2018-08-01 00:00:00",
        "timezone": "+0300",
        "viewed": false
    }],
    "_links": {
        "last": {
            "href": "measurements?page=10",
            "title": "last page"
        },
        "next": {
            "href": "measurements?page=2",
            "title": "next page"
        },
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "measurements",
            "title": "measurements"
        }
    },
    "_meta": {
        "max_results": 25,
        "page": 1,
        "total": 249
    }
}
```

Fields:

|   **Field**                  |**Type**|**Right**|     **Description**                                                         |
|------------------------------|:------:|:-------:|:----------------------------------------------------------------------------|
|*_items*                      |Object  | R       | System Objects, массив объектов типа Measurements                           |
|*_links*                      |Object  | R       | System Objects                                                              |
|*_meta*                       |Object  | R       | System Objects                                                              |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET "https://kolibri.one/api/measurements" ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Read latest test

Получение данных последнего проведенного измерения.

**Method**: `/api/measurements`

Для получения данных последнего проведенного измерения из аккаунта Doctor или MedicalStaff,
query parameters необходимо дополнять следующей конструкцией.

> where=_patient_id==[patient_id]

HTTP request

> **GET** /api/measurements?embedded={"measurements_parameters":true, "measurement_diseases":true}&sort=[("_created", -1)]&where=_patient_id==6 and succeeded==true&max_results=1

HTTP request

> **GET** /api/measurements?embedded={"measurements_parameters":true, "measurement_diseases":true}&sort=[(\"_created\", -1)]&where=succeeded==true&max_results=1

Query parameters:

| **Parameters** |   **Type**   |**Format**                                                                  |**Description**                  |
|----------------|:------------:|:---------------------------------------------------------------------------|:--------------------------------|
| *embedded*     |    string    | embedded={\"measurements_parameters\":true, \"measurement_diseases\":true} | Включить в ответ ресурсы        |
| *sort*         |    string    | sort=[(\"_created\", -1)]                                                  | Отсортировать по убыванию даты  |
| *where*        |    string    | where=succeeded==true                                                      | Где параметр равняется значению |
| *max_results*  |    string    | max_results=1                                                              | Количество результатов          |

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_items": [{
        "_created": "2018-10-22 15:40:00",
        "_etag": "008d8c713580e0d0d75099e4afc99b9bcadaed12",
        "_id": 268,
        "_links": {
            "self": {
                "href": "measurements/268",
                "title": "Measurement"
            }
        },
        "_patient_id": 1,
        "_updated": "2018-10-24 09:17:26",
        "author_status": "Pamela Lynch",
        "available_parametrs": {
            "available_count": 25,
            "total": 41
        },
        "count_of_all_diseases": 6,
        "count_of_diseases": 1,
        "count_of_findings": 7,
        "executor": "Patric Burton",
        "measurement_diseases": {
            "diseases": {
                "1": {
                    "Risk of pathologies": {
                        "11": {
                            "code": "r00",
                            "handbook_link": "https://example.com/",
                            "name": "Tachycardia, unspecified",
                            "threshold": 75,
                            "value": 79.0
                        }
                    }
                }
            },
            "findings": {
                "0": {
                    "ECG findings": {
                        "1": {
                            "code": "1.12",
                            "handbook_link": "https://example.com/",
                            "measurement_method": "Simplified Novacode Code",
                            "name": "Q wave MI; major Q waves with or without ST-T abnormalities",
                            "threshold": 66,
                            "value": 68.0
                        },
                        "17": {
                            "code": "6.5",
                            "handbook_link": "https://example.com/",
                            "measurement_method": "Simplified Novacode Code",
                            "name": "Short P-R interval",
                            "threshold": 66,
                            "value": 67.0
                        },
                        "18": {
                            "code": "6.6",
                            "handbook_link": "https://example.com/",
                            "measurement_method": "Simplified Novacode Code",
                            "name": "Intermittent aberrant atrioventricular conduction",
                            "threshold": 67,
                            "value": 70.0
                        },
                        "26": {
                            "code": "9.2",
                            "handbook_link": "https://example.com/",
                            "measurement_method": "Simplified Novacode Code",
                            "name": "Infarction/Ischemia",
                            "threshold": 66,
                            "value": 69.0
                        },
                        "3": {
                            "code": "1.22",
                            "handbook_link": "https://example.com/",
                            "measurement_method": "Simplified Novacode Code",
                            "name": "Possible Q wave MI; moderate Q waves without ST-T abnormalities",
                            "threshold": 66,
                            "value": 69.0
                        },
                        "31": {
                            "code": "2.1",
                            "handbook_link": "https://example.com/",
                            "measurement_method": "Simplified Minnesota Code",
                            "name": "First-degree AV block (AVB1)",
                            "threshold": 66,
                            "value": 67.0
                        },
                        "46": {
                            "code": "5.5",
                            "handbook_link": "https://example.com/",
                            "measurement_method": "Simplified Minnesota Code",
                            "name": "ST abnormalities without Q waves",
                            "threshold": 66,
                            "value": 66.0
                        }
                    }
                }
            }
        },
        "measurements_parameters": {
            "0": {
                "General parameters": {
                    "0": {
                        "_id": 1,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": false,
                        "name": "Heart rate",
                        "norm_max": 90.0,
                        "norm_min": 60.0,
                        "reliability": 98.0,
                        "short_name": null,
                        "threshold": 90,
                        "units": "bpm",
                        "value": 75.0
                    },
                    "1": {
                        "_id": 2,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": false,
                        "name": "Health index",
                        "norm_max": 2.0,
                        "norm_min": 0.0,
                        "reliability": 93.0,
                        "short_name": null,
                        "threshold": 90,
                        "units": "",
                        "value": 2.0
                    },
                    "2": {
                        "_id": 3,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": false,
                        "name": "Stress index",
                        "norm_max": 220.0,
                        "norm_min": 60.0,
                        "reliability": 94.0,
                        "short_name": null,
                        "threshold": 90,
                        "units": "",
                        "value": 96.7
                    }
                }
            },
            "1": {
                "CBC and blood pressure": {
                    "0": {
                        "_id": 4,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": false,
                        "name": "Diastolic blood pressure",
                        "norm_max": 80.0,
                        "norm_min": 70.0,
                        "reliability": 40.0,
                        "short_name": null,
                        "threshold": 60,
                        "units": "mmHg",
                        "value": 72.0
                    },
                    "1": {
                        "_id": 5,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": true,
                        "name": "Systolic blood pressure",
                        "norm_max": 130.0,
                        "norm_min": 120.0,
                        "reliability": 60.0,
                        "short_name": null,
                        "threshold": 60,
                        "units": "mmHg",
                        "value": 95.0
                    },
                    "2": {
                        "_id": 6,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": false,
                        "name": "Hemoglobin (HGB)",
                        "norm_max": 175.0,
                        "norm_min": 120.0,
                        "reliability": 38.0,
                        "short_name": null,
                        "threshold": 60,
                        "units": "g/l",
                        "value": 158.0
                    }
                }
            },
            "2": {
                "Carbohydrate metabolism": {
                    "0": {
                        "_id": 14,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": true,
                        "name": "Blood carbohydrate index (BCI)",
                        "norm_max": 76.8,
                        "norm_min": 55.2,
                        "reliability": 32.0,
                        "short_name": null,
                        "threshold": 60,
                        "units": "",
                        "value": 3.0
                    }
                }
            },
            "3": {
                "Electrolytic metabolism": {
                    "0": {
                        "_id": 7,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": false,
                        "name": "Potassium (K)",
                        "norm_max": 4.5,
                        "norm_min": 3.5,
                        "reliability": 36.0,
                        "short_name": null,
                        "threshold": 60,
                        "units": "mmol/l",
                        "value": 4.0
                    },
                    "1": {
                        "_id": 8,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": false,
                        "name": "Sodium (Na)",
                        "norm_max": 145.0,
                        "norm_min": 136.0,
                        "reliability": 44.0,
                        "short_name": null,
                        "threshold": 60,
                        "units": "mmol/l",
                        "value": 143.0
                    },
                    "2": {
                        "_id": 9,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": true,
                        "name": "Calcium (Ca)",
                        "norm_max": 3.0,
                        "norm_min": 2.25,
                        "reliability": 42.0,
                        "short_name": null,
                        "threshold": 60,
                        "units": "mmol/l",
                        "value": 2.0
                    }
                }
            },
            "4": {
                "Heart activity": {
                    "0": {
                        "_id": 15,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": false,
                        "name": "RR interval",
                        "norm_max": 1200.0,
                        "norm_min": 600.0,
                        "reliability": 90.0,
                        "short_name": null,
                        "threshold": 90,
                        "units": "ms",
                        "value": 895.0
                    },
                    "1": {
                        "_id": 16,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": false,
                        "name": "P-wave",
                        "norm_max": 90.0,
                        "norm_min": 70.0,
                        "reliability": 95.0,
                        "short_name": null,
                        "threshold": 90,
                        "units": "ms",
                        "value": 74.0
                    },
                    "10": {
                        "_id": 25,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": true,
                        "name": "QTc interval",
                        "norm_max": 440.0,
                        "norm_min": 350.0,
                        "reliability": 93.0,
                        "short_name": null,
                        "threshold": 90,
                        "units": "ms",
                        "value": 308.0
                    },
                    "2": {
                        "_id": 17,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": true,
                        "name": "PR segment",
                        "norm_max": 120.0,
                        "norm_min": 50.0,
                        "reliability": 98.0,
                        "short_name": null,
                        "threshold": 90,
                        "units": "ms",
                        "value": 41.0
                    },
                    "4": {
                        "_id": 19,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": false,
                        "name": "QRS complex",
                        "norm_max": 100.0,
                        "norm_min": 65.0,
                        "reliability": 90.0,
                        "short_name": null,
                        "threshold": 90,
                        "units": "ms",
                        "value": 70.0
                    },
                    "6": {
                        "_id": 21,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": true,
                        "name": "ST segment",
                        "norm_max": 120.0,
                        "norm_min": 80.0,
                        "reliability": 95.0,
                        "short_name": null,
                        "threshold": 90,
                        "units": "ms",
                        "value": 124.0
                    },
                    "7": {
                        "_id": 22,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": true,
                        "name": "ST interval",
                        "norm_max": 320.0,
                        "norm_min": 270.0,
                        "reliability": 92.0,
                        "short_name": null,
                        "threshold": 90,
                        "units": "ms",
                        "value": 256.0
                    },
                    "8": {
                        "_id": 23,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": true,
                        "name": "T-wave",
                        "norm_max": 160.0,
                        "norm_min": 130.0,
                        "reliability": 96.0,
                        "short_name": null,
                        "threshold": 90,
                        "units": "ms",
                        "value": 122.0
                    },
                    "9": {
                        "_id": 24,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": false,
                        "name": "Morphology of T-wave",
                        "norm_max": null,
                        "norm_min": "Normal",
                        "reliability": 92.0,
                        "short_name": null,
                        "threshold": 90,
                        "units": "",
                        "value": "Normal"
                    }
                }
            },
            "5": {
                "Heart rate variability (HRV)": {
                    "2": {
                        "_id": 28,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": false,
                        "name": "Autonomic balance index",
                        "norm_max": null,
                        "norm_min": null,
                        "reliability": 96.0,
                        "short_name": "AB index",
                        "threshold": 90,
                        "units": null,
                        "value": 172.4
                    },
                    "3": {
                        "_id": 29,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": false,
                        "name": "Normalized index of summary effect of regulation",
                        "norm_max": null,
                        "norm_min": null,
                        "reliability": 98.0,
                        "short_name": "SER index",
                        "threshold": 90,
                        "units": null,
                        "value": 4.9
                    }
                }
            },
            "6": {
                "Lipid metabolism": {
                    "0": {
                        "_id": 10,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": true,
                        "name": "Triglycerides (TG)",
                        "norm_max": 3.29,
                        "norm_min": 0.65,
                        "reliability": 36.0,
                        "short_name": null,
                        "threshold": 60,
                        "units": "mmol/l",
                        "value": 6.0
                    },
                    "1": {
                        "_id": 11,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": true,
                        "name": "Low-density lipoproteins (LDL-C)",
                        "norm_max": 5.44,
                        "norm_min": 2.15,
                        "reliability": 42.0,
                        "short_name": "LDL-C",
                        "threshold": 60,
                        "units": "mmol/l",
                        "value": 2.0
                    },
                    "2": {
                        "_id": 12,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": false,
                        "name": "High-density lipoproteins (HDL-C)",
                        "norm_max": 1.91,
                        "norm_min": 0.78,
                        "reliability": 33.0,
                        "short_name": "HDL-C",
                        "threshold": 60,
                        "units": "mmol/l",
                        "value": 1.0
                    },
                    "3": {
                        "_id": 13,
                        "handbook_link": "https://example.com/",
                        "is_out_of_norms": false,
                        "name": "Cholesterol (CHOL)",
                        "norm_max": 7.15,
                        "norm_min": 4.12,
                        "reliability": 41.0,
                        "short_name": "CHOL",
                        "threshold": 60,
                        "units": "mmol/l",
                        "value": 5.0
                    }
                }
            }
        },
        "note": null,
        "num": 249,
        "remote_viewed": true,
        "responsible": "Patric Burton",
        "sourcesignal_noisestd_extra": 0.0,
        "sourcesignal_noisestd_reliability": 100.0,
        "sourcesignal_noisestd_value": 7.0,
        "sourcesignal_usefulpercentage_extra": 0.0,
        "sourcesignal_usefulpercentage_reliability": 100.0,
        "sourcesignal_usefulpercentage_value": 100.0,
        "status_text": "Repeat test, many extraneous noises.",
        "succeeded": true,
        "timestamp": "2018-10-22 15:40:00",
        "timezone": "+0300",
        "viewed": true
    }],
    "_links": {
        "last": {
            "href": "measurements?max_results=1&where=succeeded==true&sort=[(\"_created\", -1)]&page=201",
            "title": "last page"
        },
        "next": {
            "href": "measurements?max_results=1&where=succeeded==true&sort=[(\"_created\", -1)]&page=2",
            "title": "next page"
        },
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "measurements?max_results=1&where=succeeded==true&sort=[(\"_created\", -1)]",
            "title": "measurements"
        }
    },
    "_meta": {
        "max_results": 1,
        "page": 1,
        "total": 201
    }
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET "https://kolibri.one/api/measurements?embedded={\"measurements_parameters\":true, \"measurement_diseases\":true}&sort=[(\"_created\", -1)]&where=succeeded==true&max_results=1" ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Read ECG

Получение данных проведенного измерения c ECG.

**Method**: `/api/measurements/[id]`

Query parameters:

| **Parameters** |   **Type**   |**Description**               |
|----------------|:------------:|:-----------------------------|
|  *id*          |    number    | ID записи                    |
|  *embedded*    |    number    | Дополнить объектом           |

HTTP request

> **GET** api/measurements/268?embedded={"ecg": 1}

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-22 15:40:00",
    "_etag": "008d8c713580e0d0d75099e4afc99b9bcadaed12",
    "_id": 268,
    "_links": {
        "collection": {
            "href": "measurements",
            "title": "measurements"
        },
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "measurements/268",
            "title": "Measurement"
        }
    },
    "_patient_id": 1,
    "_updated": "2018-10-24 09:17:26",
    "author_status": "Pamela Lynch",
    "available_parametrs": {
        "available_count": 25,
        "total": 41
    },
    "count_of_diseases": 6,
    "count_of_findings": 7,
    "ecg": [{
        "_created": "2018-10-22 10:04:46",
        "_etag": null,
        "_id": 268,
        "_patient_id": 1,
        "_updated": "2018-10-22 10:04:46",
        "ecg_array_data": [{
            "value": 0.436578
        }, {
            "value": 0.170028
        }, {
            "value": 0.082113
        }, {
            "value": -0.015527
        }, {
            "value": -0.045591
        }, {
            "value": -0.067038
        }, {
            "value": -0.062134
        }, {
            "value": -0.084447
        }, {
            "value": -0.098292
        }, {
            "value": -0.078653
        }, {
            "value": -0.064293
        }, {
            "value": -0.059773
        }, {
            "value": -0.058689
        }],
        "measurements_parameters": {
            "ecg_heartrate": {
                "name": "Heart rate",
                "value": "63 bpm"
            },
            "ecg_printerval": {
                "name": "PR interval",
                "value": "118 ms"
            },
            "ecg_prsegment": {
                "name": "PR segment",
                "value": "41 ms"
            },
            "ecg_pwave": {
                "name": "P-wave",
                "value": "74 ms"
            },
            "ecg_qrs": {
                "name": "QRS complex",
                "value": "70 ms"
            },
            "ecg_qtc": {
                "name": "QTc interval",
                "value": "308 ms"
            },
            "ecg_qtinterval": {
                "name": "QT interval",
                "value": "369 ms"
            },
            "ecg_rr": {
                "name": "RR interval",
                "value": "895 ms"
            },
            "ecg_stinterval": {
                "name": "ST interval",
                "value": "256 ms"
            },
            "ecg_stsegment": {
                "name": "ST segment",
                "value": "124 ms"
            },
            "ecg_twave": {
                "name": "T-wave",
                "value": "122 ms"
            },
            "ecg_twavetype": {
                "name": "Morphology of T-wave",
                "value": "Normal"
            }
        }
    }],
    "executor": "Patric Burton",
    "note": null,
    "num": 249,
    "remote_viewed": true,
    "responsible": "Patric Burton",
    "sourcesignal_noisestd_extra": 0.0,
    "sourcesignal_noisestd_reliability": 100.0,
    "sourcesignal_noisestd_value": 7.0,
    "sourcesignal_usefulpercentage_extra": 0.0,
    "sourcesignal_usefulpercentage_reliability": 100.0,
    "sourcesignal_usefulpercentage_value": 100.0,
    "status_text": "Repeat test, many extraneous noises.",
    "succeeded": true,
    "timestamp": "2018-10-22 15:40:00",
    "timezone": "+0300",
    "viewed": true
}
```

Fields:

|   **Field**                                |**Type**|**Right**|     **Description**                                                 |
|--------------------------------------------|:------:|:-------:|:--------------------------------------------------------------------|
|*_created*                                  |string  | R       | Дата создания записи                                                |
|*_etag*                                     |string  | R       | ETag or entity tag                                                  |
|*_id*                                       |string  | R       | Уникальный идентификатор записи                                     |
|*_updated*                                  |string  | R       | Дата последнего обновления записи                                   |
|*_patient_id*                               |number  | R       | ID пациента, Patient._id                                            |
|*author_status*                             |string  | R       | Автор статуса                                                       |
|*available_parametrs*                       |Object  | R       | Количество доступных параметров согласно плану пользователя         |
|*count_of_all_diseases*                     |number  | R       | Количество обнаруженных diseases в измерении                        |
|*count_of_diseases*                         |number  | R       | Количество отображаемых diseases согласно плану пользователя        |
|*count_of_findings*                         |number  | R       | Количество отображаемых findings                                    |
|*executor*                                  |string  | R       | Автор проведенного измерения                                        |
|*measurement_diseases*                      |Object  | R       | Асоциативный массив обнаруженных diseases и findings                |
|*measurements_parameters*                   |Object  | R       | Асоциативный массив параметров                                      |
|*note*                                      |string  | R       | Примечание к измерению                                              |
|*num*                                       |number  | R       | Порядковый номер измерения для конкретного пользователя (пациента)  |
|*remote_viewed*                             |bool    | R       | Отображает просмотр удаленным доктором                              |
|*responsible*                               |string  | R       | ответственный за измерение                                          |
|*sourcesignal_noisestd_extra*               |number  | R       | Шум источника сигнала                                               |
|*sourcesignal_noisestd_reliability*         |number  | R       | Уровень шума источника сигнала                                      |
|*sourcesignal_noisestd_value*               |number  | R       | Значение шума источника сигнала                                     |
|*sourcesignal_usefulpercentage_extra*       |number  | R       |                                                                     |
|*sourcesignal_usefulpercentage_reliability* |number  | R       |                                                                     |
|*sourcesignal_usefulpercentage_value*       |number  | R       |                                                                     |
|*status_text*                               |string  | R       | Значение статуса установленный удаленным доктором                   |
|*succeeded*                                 |bool    | R       | Отображает успещность проведенного измерения                        |
|*timestamp*                                 |string  | R       | Дата проведения измерения                                           |
|*timezone*                                  |string  | R       | Временная зона проведения измерения                                 |
|*viewed*                                    |bool    | R       | Отображает значение о просмотре измерения                           |
|*ecg*                                       |bool    | R       | Кардиограмма                                                        |

measurements_parameters:

``` python
measurements_parameters = {
    "ecg_heartrate": {          # Системное название параметра
        "name": "Heart rate",   # Название параметра
        "value": "63 bpm"       # Значение параметра
    },
    "ecg_printerval": {         # Системное название параметра
        "name": "PR interval",  # Название параметра
        "value": "118 ms"       # Значение параметра
    }
}
```

ecg:

``` python
ecg = {
    "ecg_array_data":           # Массив значений ECG
    [
        {
            "value": 0.436578   # Значение
        },
        {
            "value": 0.170028   # Значение
        }
    ]
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET "https://kolibri.one/api/measurements/268?embedded={\"ecg\": 1}" ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Read Dynamic Parameters

Получение данных параметров в динамике.

**Method**: `/api/measurements/dynamic`

HTTP request

> **POST** /api/measurements/dynamic

Request body

``` json
{
    "patient_id": 1,
    "ids": [
        1,
        2,
        3
    ],
    "start_date": "2018-10-13",
    "end_date": "2018-10-14"
}
```

Fields:

|**Field**   |**Type**|**Right**|**Description**            |
|------------|:------:|:-------:|:--------------------------|
|*patient_id*|number  |W        |Patient ID                 |
|*ids*       |array   |W        |Available Parameters ID    |
|*start_date*|string  |W        |Start date find parameters |
|*end_date*  |string  |W        |End date find parameters   |

Response body

If successful, the response body contains data with the following structure:

``` json
{
    "_status": "OK",
    "dataProvider": [{
            "date": "2018-10-14 15:40:00",
            "health_index": 1.0,
            "heart_rate": 71.0,
            "noice": 13.0,
            "num": 225,
            "signal_quality": 97.0,
            "stress_index": 97.5,
            "test": 244
        },
        {
            "date": "2018-10-14 07:50:00",
            "health_index": 2.0,
            "heart_rate": 95.0,
            "noice": 23.0,
            "num": 224,
            "signal_quality": 92.0,
            "stress_index": 97.3,
            "test": 243
        }
    ],
    "keys": [
        "heart_rate",
        "stress_index",
        "health_index"
    ],
    "names": {
        "health_index": "Health index",
        "heart_rate": "Heart rate",
        "stress_index": "Stress index"
    },
    "norms": {
        "health_index": {
            "max": 2.0,
            "min": 0.0
        },
        "heart_rate": {
            "max": 90.0,
            "min": 60.0
        },
        "stress_index": {
            "max": 220.0,
            "min": 60.0
        }
    },
    "units": {
        "health_index": null,
        "heart_rate": "bpm",
        "stress_index": null
    }
}
```

Fields:

|   **Field**          |**Type**|**Right**|     **Description**                                                 |
|----------------------|:------:|:-------:|:--------------------------------------------------------------------|
|*_status*             |string  |         | Статус операции                                                     |
|*dataProvider*        |array   |         | Значения параметров                                                 |
|*keys*                |map     |         | Системные имена параметров                                          |
|*names*               |map     |         | Асоциативный массив названий для параметров                         |
|*norms*               |map     |         | Асоциативный массив норм для параметров                             |
|*units*               |map     |         | Асоциативный массив единиц измерений для параметров                 |

dataProvider:

``` python
dataProvider =
[                                       # Массив
    {
        "date": "2018-10-14 15:40:00",  # Дата проаедения измерения
        "health_index": 1.0,            # Значения параметра
        "heart_rate": 71.0,             # Значения параметра
        "noice": 13.0,                  # Значения шума
        "num": 225,                     # num измерения
        "signal_quality": 97.0,         # Значения сигнала
        "stress_index": 97.5,           # Значения параметра
        "test": 244                     # id измерения
    }
]
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v POST https://kolibri.one/api/measurements/dynamic ^
patient_id:=1 ^
start_date="2018-10-13" ^
end_date="2018-10-14" ^
ids:=[1,2,3] ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Generate PDF Test

Создание PDF документа с данными измерения.

**Method**: `/api/measurement/[int:measurement_id]/print`

Query parameters:

| **Parameters** |   **Type**   |**Description** |
|----------------|:------------:|:---------------|
|*measurement_id*|    number    | Measurement ID |

HTTP request

> **GET** /api/measurement/268/print

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> NOTE: binary data not shown in terminal

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/measurement/268/print ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Dynamic Parameters print

Создание XLS документа с данными параметров в динамике.

**Method**: `/api/measurements/dynamic/print`

HTTP request

> **POST** /api/measurements/dynamic/print

Request body

``` json
{
    "patient_id": 6,
    "ids": [
        1,
        2,
        3
    ],
    "start_date": "2018-10-13",
    "end_date": "2018-10-19"
}
```

Fields:

|**Field**   |**Type**|**Right**|**Description**            |
|------------|:------:|:-------:|:--------------------------|
|*patient_id*|number  |W        |Patient ID                 |
|*ids*       |array   |W        |Available Parameters ID    |
|*start_date*|string  |W        |Start date find parameters |
|*end_date*  |string  |W        |End date find parameters   |

Response body

If successful, the response body contains data with the following structure:

> NOTE: binary data not shown in terminal

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v POST https://kolibri.one/api/measurements/dynamic/print ^
patient_id:=6 ^
start_date="2018-10-13" ^
end_date="2018-10-19" ^
ids:=[1,2,3] ^
authorization:"Bearer eyJpYXQiOjE1NDA0MjA3MzMsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxOTU2NzMzfQ.eyJsb2dpbiI6ImRvY3RvckBtYWlsLnRlc3QifQ"
```

[Menu](#kolibri-restful-api-manual)

---

#### Send Dynamic Parameters via email

Создание XLS документа с данными параметров в динамике и отправление на заданный электронный адрес.

**Method**: `/api/measurements/dynamic/send`

HTTP request

> **POST** /api/measurements/dynamic/send

Request body

``` json
{
    "recipient": "vrfx@psles.com",
    "patient_id": 6,
    "ids": [
        1,
        2,
        3
    ],
    "start_date": "2018-10-13",
    "end_date": "2018-10-19"
}
```

Fields:

|**Field**   |**Type**|**Right**|**Description**            |
|------------|:------:|:-------:|:--------------------------|
|*recipient* |string  |W        |Получатель письма          |
|*patient_id*|number  |W        |Patient ID                 |
|*ids*       |array   |W        |Available Parameters ID    |
|*start_date*|string  |W        |Start date find parameters |
|*end_date*  |string  |W        |End date find parameters   |

Response body

If successful, the response body contains data with the following structure:

``` json
{
    "_status": "OK"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v POST https://kolibri.one/api/measurements/dynamic/send ^
recipient="qjrp@mailfs.com" ^
patient_id:=6 ^
start_date="2018-10-13" ^
end_date="2018-10-19" ^
ids:=[1,2,3] ^
authorization:"Bearer eyJpYXQiOjE1NDA0MjA3MzMsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxOTU2NzMzfQ.eyJsb2dpbiI6ImRvY3RvckBtYWlsLnRlc3QifQ"
```

[Menu](#kolibri-restful-api-manual)

---

#### Send test via email

Создание XLS документа с данными измерения и отправление на заданный электронный адрес.

**Method**: `/api/measurement/[int:measurement_id]/send`

Query parameters:

| **Parameters** |   **Type**   |**Description**    |
|----------------|:------------:|:------------------|
|*measurement_id*|    number    | Measurement ID    |

HTTP request

> **POST** /api/measurement/268/send

Request body

``` json
{
    "recipient": "vrfx@psles.com"
}
```

Response body

If successful, the response body contains data with the following structure:

``` json
{
    "_status": "OK"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v POST https://kolibri.one/api/measurement/268/send ^
recipient="vrfx@psles.com" ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Test available parameters

Получение доступных параметров в текущем тарифном плане пользователя.

**Method**: `/api/measurements/available/parameters/[int:patient_id]`

Query parameters:

| **Parameters** |   **Type**   |**Description**               |
|----------------|:------------:|:-----------------------------|
|  *patient_id*  |    number    | Patient ID                   |

HTTP request

> **GET** api/measurements/available/parameters/1

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_status": "OK",
    "available_count": 25,
    "available_tests": {
        "0": {
            "General parameters": {
                "0": {
                    "chart_available": true,
                    "id": 1,
                    "name": "Heart rate",
                    "short_name": null,
                    "value": true
                },
                "1": {
                    "chart_available": true,
                    "id": 2,
                    "name": "Health index",
                    "short_name": null,
                    "value": true
                },
                "2": {
                    "chart_available": true,
                    "id": 3,
                    "name": "Stress index",
                    "short_name": null,
                    "value": true
                }
            }
        },
        "1": {
            "CBC and blood pressure": {
                "0": {
                    "chart_available": true,
                    "id": 4,
                    "name": "Diastolic blood pressure",
                    "short_name": null,
                    "value": true
                },
                "1": {
                    "chart_available": true,
                    "id": 5,
                    "name": "Systolic blood pressure",
                    "short_name": null,
                    "value": true
                },
                "2": {
                    "chart_available": true,
                    "id": 6,
                    "name": "Hemoglobin (HGB)",
                    "short_name": null,
                    "value": true
                }
            }
        },
        "2": {
            "Carbohydrate metabolism": {
                "0": {
                    "chart_available": true,
                    "id": 14,
                    "name": "Blood carbohydrate index (BCI)",
                    "short_name": null,
                    "value": true
                }
            }
        },
        "3": {
            "Electrolytic metabolism": {
                "0": {
                    "chart_available": true,
                    "id": 7,
                    "name": "Potassium (K)",
                    "short_name": null,
                    "value": true
                },
                "1": {
                    "chart_available": true,
                    "id": 8,
                    "name": "Sodium (Na)",
                    "short_name": null,
                    "value": true
                },
                "2": {
                    "chart_available": true,
                    "id": 9,
                    "name": "Calcium (Ca)",
                    "short_name": null,
                    "value": true
                }
            }
        },
        "4": {
            "Heart activity": {
                "0": {
                    "chart_available": true,
                    "id": 15,
                    "name": "RR interval",
                    "short_name": null,
                    "value": true
                },
                "1": {
                    "chart_available": true,
                    "id": 16,
                    "name": "P-wave",
                    "short_name": null,
                    "value": true
                },
                "10": {
                    "chart_available": true,
                    "id": 25,
                    "name": "QTc interval",
                    "short_name": null,
                    "value": true
                },
                "2": {
                    "chart_available": true,
                    "id": 17,
                    "name": "PR segment",
                    "short_name": null,
                    "value": true
                },
                "3": {
                    "chart_available": true,
                    "id": 18,
                    "name": "PR interval",
                    "short_name": null,
                    "value": false
                },
                "4": {
                    "chart_available": true,
                    "id": 19,
                    "name": "QRS complex",
                    "short_name": null,
                    "value": true
                },
                "5": {
                    "chart_available": true,
                    "id": 20,
                    "name": "QT interval",
                    "short_name": null,
                    "value": false
                },
                "6": {
                    "chart_available": true,
                    "id": 21,
                    "name": "ST segment",
                    "short_name": null,
                    "value": true
                },
                "7": {
                    "chart_available": true,
                    "id": 22,
                    "name": "ST interval",
                    "short_name": null,
                    "value": true
                },
                "8": {
                    "chart_available": true,
                    "id": 23,
                    "name": "T-wave",
                    "short_name": null,
                    "value": true
                },
                "9": {
                    "chart_available": false,
                    "id": 24,
                    "name": "Morphology of T-wave",
                    "short_name": null,
                    "value": true
                }
            }
        },
        "5": {
            "Heart rate variability (HRV)": {
                "0": {
                    "chart_available": true,
                    "id": 26,
                    "name": "Index of adequacy of the regulatory processes",
                    "short_name": "ARP index",
                    "value": false
                },
                "1": {
                    "chart_available": true,
                    "id": 27,
                    "name": "Autonomic rate index",
                    "short_name": "AR index",
                    "value": false
                },
                "10": {
                    "chart_available": true,
                    "id": 36,
                    "name": "Activity of parasympathetic autonomic regulation",
                    "short_name": "RMSSD",
                    "value": false
                },
                "11": {
                    "chart_available": true,
                    "id": 37,
                    "name": "The number of cardiac intervals with a difference of more than 50 ms, %",
                    "short_name": "pNN50",
                    "value": false
                },
                "12": {
                    "chart_available": true,
                    "id": 38,
                    "name": "Standard deviation of the normal-to-normal intervals",
                    "short_name": "SDNN",
                    "value": false
                },
                "13": {
                    "chart_available": true,
                    "id": 39,
                    "name": "Mean RR-interval",
                    "short_name": "MeanRR",
                    "value": false
                },
                "14": {
                    "chart_available": true,
                    "id": 40,
                    "name": "Min RR-interval",
                    "short_name": "MinRR",
                    "value": false
                },
                "15": {
                    "chart_available": true,
                    "id": 41,
                    "name": "Max RR-interval",
                    "short_name": "MaxRR",
                    "value": false
                },
                "2": {
                    "chart_available": true,
                    "id": 28,
                    "name": "Autonomic balance index",
                    "short_name": "AB index",
                    "value": true
                },
                "3": {
                    "chart_available": true,
                    "id": 29,
                    "name": "Normalized index of summary effect of regulation",
                    "short_name": "SER index",
                    "value": true
                },
                "4": {
                    "chart_available": true,
                    "id": 30,
                    "name": "Conditional index of activity of the sympathetic element of regulation",
                    "short_name": "ASER index",
                    "value": false
                },
                "5": {
                    "chart_available": true,
                    "id": 31,
                    "name": "The most probable level of functioning of cardiovascular system",
                    "short_name": "FCS index",
                    "value": false
                },
                "6": {
                    "chart_available": true,
                    "id": 32,
                    "name": "Maximum amplitude of regulatory influences",
                    "short_name": "MARI",
                    "value": false
                },
                "7": {
                    "chart_available": true,
                    "id": 33,
                    "name": "Triangular interpolation of the normal-to-normal interval of a histogram",
                    "short_name": "TINN",
                    "value": false
                },
                "8": {
                    "chart_available": true,
                    "id": 34,
                    "name": "HRV triangular index",
                    "short_name": "HRVti",
                    "value": false
                },
                "9": {
                    "chart_available": true,
                    "id": 35,
                    "name": "Deviation of heart rate",
                    "short_name": "sdHR",
                    "value": false
                }
            }
        },
        "6": {
            "Lipid metabolism": {
                "0": {
                    "chart_available": true,
                    "id": 10,
                    "name": "Triglycerides (TG)",
                    "short_name": null,
                    "value": true
                },
                "1": {
                    "chart_available": true,
                    "id": 11,
                    "name": "Low-density lipoproteins (LDL-C)",
                    "short_name": "LDL-C",
                    "value": true
                },
                "2": {
                    "chart_available": true,
                    "id": 12,
                    "name": "High-density lipoproteins (HDL-C)",
                    "short_name": "HDL-C",
                    "value": true
                },
                "3": {
                    "chart_available": true,
                    "id": 13,
                    "name": "Cholesterol (CHOL)",
                    "short_name": "CHOL",
                    "value": true
                }
            }
        }
    },
    "total": 41,
    "unavailable_count": 16
}
```

Fields:

|   **Field**                                |**Type**|**Right**|     **Description**                                                 |
|--------------------------------------------|:------:|:-------:|:--------------------------------------------------------------------|
|*_status*                                   |number  | R       | Статус операции                                                     |
|*available_count*                           |number  | R       | Количество доступных параметров согласно плану пользователя         |
|*available_tests*                           |Object  | R       | Асоциативный массив параметров                                      |
|*total*                                     |number  | R       | Количество доступных параметров в системе                           |
|*unavailable_count*                         |number  | R       | Количество не доступных параметров согласно плану пользователя      |

available_tests:

``` python
available_tests = {
    "0": {                                          # Индекс очередности отображения категории
        "General parameters": {                     # Название категории
            "0": {                                  # Индекс очередности отображения элемента
                "chart_available": True,            # Доступен ли для отображения на графиках
                "id": 1,                            # ID элемента
                "name": "Heart rate",               # Название элемента
                "short_name": None,                 # Сокращенное название элемента
                "value": True                       # Доступен ли в плане пользователя
            }
        }
    },
    "5": {                                          # Индекс очередности отображения категории
        "Heart rate variability (HRV)": {           # Название категории
            "9": {                                  # Индекс очередности отображения элемента
                "chart_available": True,            # Доступен ли для отображения на графиках
                "id": 35,                           # ID элемента
                "name": "Deviation of heart rate",  # Название элемента
                "short_name": "sdHR",               # Сокращенное название элемента
                "value": False                      # Доступен ли в плане пользователя
            }
        }
    }
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/measurements/available/parameters/1 ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Upload measurements to DB

Загрузка проведенного измерения в БД после математического аппарата.

**Method**: `/api/upload-measurements`

HTTP request

> **POST** /api/upload-measurements

Request body

``` json
{
    "user_id": 3,
    "personal_calculation_flush": 0,
    "time_zone": "+0300",
    "patient_id": 4,
    "staff_id": 1,
    "mat_version": 0,
    "test_params": {
        "ECG.HeartRate": {
            "value": 71,
            "reliability": 99,
            "extra": 0
        },
        "HRV.RMSSD": {
            "value": 37.9,
            "reliability": 98,
            "extra": 0
        },
        "Blood.Pulse": {
            "value": 86,
            "reliability": 95,
            "extra": 0
        },
        "Blood.Calcium": {
            "value": 2,
            "reliability": 42,
            "extra": 0
        },
        "DxNC.19": {
            "value": 5.6,
            "reliability": 57,
            "extra": 0
        },
        "DxNC.14": {
            "value": 5.1,
            "reliability": 50,
            "extra": 0
        },
        "DxMC.1": {
            "value": 1.11,
            "reliability": 48,
            "extra": 0
        },
        "DxMC.14": {
            "value": 5.3,
            "reliability": 47,
            "extra": 0
        },
        "HRV.HRVTi": {
            "value": 10.1,
            "reliability": 96,
            "extra": 0
        },
        "DxICD10.I45.6": {
            "value": 1,
            "reliability": 61,
            "extra": 0
        },
        "DxMC.7": {
            "value": 4.11,
            "reliability": 51,
            "extra": 0
        },
        "Blood.Triglycerides": {
            "value": 5,
            "reliability": 47,
            "extra": 0
        },
        "DxMC.27": {
            "value": 9.2,
            "reliability": 68,
            "extra": 0
        },
        "DxICD10.I44.5": {
            "value": 1,
            "reliability": 58,
            "extra": 0
        },
        "SourceSignal.NoiseStD": {
            "value": 16,
            "reliability": 100,
            "extra": 0
        },
        "HRV.VPR": {
            "value": 3.3,
            "reliability": 99,
            "extra": 0
        },
        "Blood.Hemoglobin": {
            "value": 169,
            "reliability": 42,
            "extra": 0
        },
        "Blood.SystolicNBP": {
            "value": 96,
            "reliability": 47,
            "extra": 0
        },
        "DxMC.13": {
            "value": 5.2,
            "reliability": 38,
            "extra": 0
        },
        "HRV.Mo": {
            "value": 0.8,
            "reliability": 93,
            "extra": 0
        },
        "DxNC.15": {
            "value": 5.2,
            "reliability": 49,
            "extra": 0
        },
        "ECG.TwaveType": {
            "value": 1,
            "reliability": 98,
            "extra": 0
        },
        "HRV.TINN": {
            "value": 167.0,
            "reliability": 95,
            "extra": 0
        },
        "DxMC.17": {
            "value": 6.41,
            "reliability": 59,
            "extra": 0
        },
        "DxMC.18": {
            "value": 6.5,
            "reliability": 70,
            "extra": 0
        },
        "DxICD10.R94.31": {
            "value": 1,
            "reliability": 68,
            "extra": 0
        },
        "DxMC.24": {
            "value": 7.7,
            "reliability": 54,
            "extra": 0
        },
        "HRV.meanHR": {
            "value": 90,
            "reliability": 97,
            "extra": 0
        },
        "HRV.SI": {
            "value": 96.8,
            "reliability": 94,
            "extra": 0
        },
        "HRV.AMo": {
            "value": 45.8,
            "reliability": 94,
            "extra": 0
        },
        "DxNC.16": {
            "value": 5.3,
            "reliability": 37,
            "extra": 0
        },
        "DxMC.21": {
            "value": 7.21,
            "reliability": 58,
            "extra": 0
        },
        "DxICD10.I44.0": {
            "value": 1,
            "reliability": 73,
            "extra": 0
        },
        "DxMC.16": {
            "value": 6.3,
            "reliability": 48,
            "extra": 0
        },
        "ECG.RR": {
            "value": 901,
            "reliability": 98,
            "extra": 0
        },
        "DxNC.9": {
            "value": 3.31,
            "reliability": 60,
            "extra": 0
        },
        "DxMC.8": {
            "value": 4.12,
            "reliability": 43,
            "extra": 0
        },
        "DxNC.17": {
            "value": 5.4,
            "reliability": 38,
            "extra": 0
        },
        "DxICD10.I51.7": {
            "value": 1,
            "reliability": 66,
            "extra": 0
        },
        "DxNC.2": {
            "value": 1.42,
            "reliability": 64,
            "extra": 0
        },
        "DxICD10.I48": {
            "value": 1,
            "reliability": 74,
            "extra": 0
        },
        "DxNC.8": {
            "value": 3.3,
            "reliability": 44,
            "extra": 0
        },
        "DxNC.18": {
            "value": 5.5,
            "reliability": 63,
            "extra": 0
        },
        "DxICD10.I45.1": {
            "value": 1,
            "reliability": 78,
            "extra": 0
        },
        "ECG.QRS": {
            "value": 82,
            "reliability": 99,
            "extra": 0
        },
        "DxMC.10": {
            "value": 4.3,
            "reliability": 56,
            "extra": 0
        },
        "DxMC.6": {
            "value": 3.1,
            "reliability": 60,
            "extra": 0
        },
        "DxICD10.R00.1": {
            "value": 1,
            "reliability": 67,
            "extra": 0
        },
        "HRV.PARS": {
            "value": 2,
            "reliability": 92,
            "extra": 0
        },
        "HRV.mean": {
            "value": 902.1,
            "reliability": 98,
            "extra": 0
        },
        "Blood.DiastolicNBP": {
            "value": 67,
            "reliability": 56,
            "extra": 0
        },
        "DxMC.11": {
            "value": 4.4,
            "reliability": 56,
            "extra": 0
        },
        "DxNC.4": {
            "value": 3.1,
            "reliability": 46,
            "extra": 0
        },
        "ECG.STsegment": {
            "value": 132,
            "reliability": 94,
            "extra": 0
        },
        "HRV.CV": {
            "value": 4.5,
            "reliability": 98,
            "extra": 0
        },
        "DxICD10.I47.1": {
            "value": 1,
            "reliability": 64,
            "extra": 0
        },
        "ECG.QTc": {
            "value": 347,
            "reliability": 94,
            "extra": 0
        },
        "SourceSignal.UsefulPercentage": {
            "value": 93,
            "reliability": 100,
            "extra": 0
        },
        "DxMC.19": {
            "value": 6.6,
            "reliability": 45,
            "extra": 0
        },
        "DxMC.15": {
            "value": 5.4,
            "reliability": 54,
            "extra": 0
        },
        "DxICD10.I44.7": {
            "value": 1,
            "reliability": 55,
            "extra": 0
        },
        "Blood.Sodium": {
            "value": 139,
            "reliability": 45,
            "extra": 0
        },
        "DxMC.20": {
            "value": 7.11,
            "reliability": 51,
            "extra": 0
        },
        "DxNC.5": {
            "value": 3.11,
            "reliability": 43,
            "extra": 0
        },
        "DxNC.3": {
            "value": 2.1,
            "reliability": 44,
            "extra": 0
        },
        "Blood.LDL": {
            "value": 3,
            "reliability": 45,
            "extra": 0
        },
        "DxICD10.R00": {
            "value": 1,
            "reliability": 66,
            "extra": 0
        },
        "ECG.PRsegment": {
            "value": 47,
            "reliability": 91,
            "extra": 0
        },
        "DxNC.21": {
            "value": 5.8,
            "reliability": 40,
            "extra": 0
        },
        "DxNC.20": {
            "value": 5.7,
            "reliability": 57,
            "extra": 0
        },
        "DxMC.23": {
            "value": 7.6,
            "reliability": 65,
            "extra": 0
        },
        "DxMC.5": {
            "value": 1.31,
            "reliability": 61,
            "extra": 0
        },
        "Blood.Glucose": {
            "value": 3,
            "reliability": 44,
            "extra": 0
        },
        "Blood.Potassium": {
            "value": 4,
            "reliability": 49,
            "extra": 0
        },
        "DxMC.9": {
            "value": 4.2,
            "reliability": 59,
            "extra": 0
        },
        "HRV.PAPR": {
            "value": 51.8,
            "reliability": 96,
            "extra": 0
        },
        "DxNC.11": {
            "value": 3.42,
            "reliability": 54,
            "extra": 0
        },
        "DxICD10.I44.4": {
            "value": 1,
            "reliability": 58,
            "extra": 0
        },
        "DxMC.12": {
            "value": 5.1,
            "reliability": 55,
            "extra": 0
        },
        "Blood.Cholesterol": {
            "value": 4,
            "reliability": 45,
            "extra": 0
        },
        "DxMC.29": {
            "value": 9.5,
            "reliability": 66,
            "extra": 0
        },
        "DxNC.13": {
            "value": 4.12,
            "reliability": 62,
            "extra": 0
        },
        "DxICD10.I21": {
            "value": 1,
            "reliability": 60,
            "extra": 0
        },
        "DxMC.3": {
            "value": 1.21,
            "reliability": 36,
            "extra": 0
        },
        "Blood.HDL": {
            "value": 2,
            "reliability": 47,
            "extra": 0
        },
        "SourceSignal.TestAccept": {
            "value": 1,
            "reliability": 100,
            "extra": 0
        },
        "DxICD10.I45.9": {
            "value": 1,
            "reliability": 71,
            "extra": 0
        },
        "ECG.QTinterval": {
            "value": 356,
            "reliability": 92,
            "extra": 0
        },
        "DxICD10.I45.81": {
            "value": 1,
            "reliability": 65,
            "extra": 0
        },
        "ECG.Pwave": {
            "value": 79,
            "reliability": 91,
            "extra": 0
        },
        "HRV.dX": {
            "value": 0.2,
            "reliability": 96,
            "extra": 0
        },
        "DxMC.2": {
            "value": 1.12,
            "reliability": 65,
            "extra": 0
        },
        "HRV.SDNN": {
            "value": 42,
            "reliability": 94,
            "extra": 0
        },
        "DxMC.28": {
            "value": 9.1,
            "reliability": 40,
            "extra": 0
        },
        "DxNC.7": {
            "value": 3.21,
            "reliability": 68,
            "extra": 0
        },
        "DxNC.12": {
            "value": 4.11,
            "reliability": 58,
            "extra": 0
        },
        "ECG.STinterval": {
            "value": 262,
            "reliability": 93,
            "extra": 0
        },
        "DxICD10.I50": {
            "value": 1,
            "reliability": 56,
            "extra": 0
        },
        "DxMC.22": {
            "value": 7.4,
            "reliability": 63,
            "extra": 0
        },
        "DxICD10.I24": {
            "value": 1,
            "reliability": 64,
            "extra": 0
        },
        "HRV.IVR": {
            "value": 172.5,
            "reliability": 92,
            "extra": 0
        },
        "DxNC.6": {
            "value": 3.2,
            "reliability": 38,
            "extra": 0
        },
        "ECG.Twave": {
            "value": 138,
            "reliability": 90,
            "extra": 0
        },
        "DxMC.4": {
            "value": 1.22,
            "reliability": 42,
            "extra": 0
        },
        "ECG.PRinterval": {
            "value": 101,
            "reliability": 92,
            "extra": 0
        },
        "DxMC.25": {
            "value": 8.7,
            "reliability": 42,
            "extra": 0
        },
        "DxMC.26": {
            "value": 8.8,
            "reliability": 36,
            "extra": 0
        },
        "HRV.pNN50": {
            "value": 29,
            "reliability": 92,
            "extra": 0
        },
        "DxNC.1": {
            "value": 1.41,
            "reliability": 37,
            "extra": 0
        },
        "DxNC.10": {
            "value": 3.41,
            "reliability": 62,
            "extra": 0
        }
    },
    "succeeded": true,
    "timestamp_without_time_zone": "2018-10-27 18:04:48",
    "personal_calculation": "",
    "ecg": "JYffPs4bLj7BKqg9JGZ+vHG9Or"
}
```

Fields:

|   **Field**                       |**Type**|**Right**|     **Description**                                                                             |
|-----------------------------------|:------:|:-------:|:------------------------------------------------------------------------------------------------|
|**user_id**                        |number  | R       | Идентификатор пользователя, USER | DOCTOR = user_id                                             |
|**staff_id**                       |number  | R       | Идентификатор медицинского персонала, MEDICAL_STAFF = staff_id                                  |
|**patient_id**                     |number  | R       | Идентификатор пациента                                                                          |
|**time_zone**                      |string  | R       | Временная зона                                                                                  |
|**timestamp_without_time_zone**    |string  | R       | Дата проведения измерения                                                                       |
|**mat_version**                    |number  | R       | Версия математического модуля                                                                   |
|**test_params**                    |Object  | R       | Ассоциативный массив параметров                                                                 |
|**succeeded**                      |bool    | R       | Статус проведенного измерения                                                                   |
|**personal_calculation_flush**     |bool    | R       | Флаг сброса персональных измерений                                                              |
|**personal_calculation**           |string  | R       | Персональные измерения                                                                          |
|**ecg**                            |string  | R       | ECG, упакованная в Base64                                                                       |

test_params:

``` python
data = {
    "DxNC.10": {                # Название параметра
        "value": 3.41,          # Значение параметра
        "reliability": 62,      # Достоверность параметра
        "extra": 0              # Extra
    }
}
```

Response body

If successful, the response body contains data with the following structure:

``` json
{
    "_status": "OK"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash

```

[Menu](#kolibri-restful-api-manual)

---

#### Upload measurements from mobile App

Загрузка проведенного измерения с мобильного приложения.

**Method**: `/api/measurements/upload`

HTTP request

> **POST** /api/measurements/upload

Request body

``` python
data = {
    "user_id": 2,                                           # ID пользователя в системе
    "patient_id": 1,                                        # ID пациента в системе
    "timestamp_without_time_zone": "2017-07-25 15:09:07",   # Отметка времени мобильного устройства
    "time_zone": "+0300",                                   # Временная зона устройства
    "device_data":                                          # Данные устройства Kolibri
    {
        "atd": 777,                                         # Давление
        "device_serial": 888,                               # Серийный номер
        "device_firmware": 999                              # Номер прошивки
    },
    "patient_data":                                         # Индивидуальные параметры пациента
    {
        "glucose": 5,                                       # уровень глюкозы
        "sBP": 120,                                         # систалическое давление
        "dBP": 80,                                          # диастолическое давление
        "personal_db_flush": 0                              # сброс персональных данных
    },
    "ecg_data":                                             # бинарные данные измерения
    [
        {
            "name": "I",                                    # Название отведения
            "value": "CnCBANhvgQCkb4EAcW=="                 # Данные отведения в Base64
        },
        {
            "name": "II",                                   # Название отведения
            "value": "CnCBANhvgQCkb4EAcW=="                 # Данные отведения в Base64
        }
    ],
    "user_parameter":                                       # НЕ ОБЯЗАТЕЛЬНЫЕ, дополнительные индивидуальные параметры пациента
    [                                                       # Эти параметры передаются транзитом, и дополняются обязательными полями
        {
            "name": "DiabetesType",                         # Название параметра и его значение
            "value": "1"
        },
        {
            "name": "Smoking",                              # Название параметра и его значение
            "value": "0"
        }
    ]
}
```

Параметры которые должны добавлятся в мобильном приложении.

Все необходимые параметры возможно получить с тела ответа /api/patient/[patient_id]

Block user parameter:

- DiabetesType  ["значение в виде строки"]
- BloodType     ["значение в виде строки"]
- BloodRhFactor ["значение в виде строки"]
- Smoking       ["значение в виде строки"]
- Drugs         ["значение в виде строки"]

Block patient data:

- age
- weight
- height
- gender
- nation

> На backend'е остается дополнение personal_db и при необходимости staff_id из таблици MedicalStaff.

Response body

If successful, the response body contains data with the following structure:

``` json
{
    "_status": "OK"
}
```

Scheme verifying:

``` json
{
    "description": "Scheme for verifying measurement from mobile phone",
    "type": "object",
    "required": [
        "user_id"
        ,"patient_id"
        ,"timestamp_without_time_zone"
        ,"time_zone"
        ,"device_data"
        ,"ecg_data"
        ,"patient_data"
        ,"user_parameter"
    ],
    "properties":
    {
        "user_id":
        {
            "type": "integer"
        },
        "patient_id":
        {
            "type": "integer"
        },
        "timestamp_without_time_zone":
        {
            "type": "string",
            "format": "date-time"
        },
        "time_zone":
        {
            "type": "string"
        },
        "device_data":
        {
            "type": "object",
            "minProperties": 1
        },
        "ecg_data":
        {
            "type": "array",
            "minItems": 1,
            "items": {
                "type": "object",
                "properties": {
                    "name": {
                        "type": "string"
                    },
                    "value": {
                        "type": "string"
                    }
                }
            }
        },
        "patient_data":
        {
            "type": "object",
            "minProperties": 1
        },
        "user_parameter":
        {
            "type": "array",
            "minItems": 1,
            "items": {
                "type": "object",
                "properties": {
                    "name": {
                        "type": "string"
                    },
                    "value": {
                        "type": "string"
                    }
                }
            }
        }
    }
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample:

``` json
{
    "user_id": 2,
    "patient_id": 1,
    "timestamp_without_time_zone": "2018-11-09 15:09:07",
    "time_zone": "+0300",
    "device_data":
    {
        "atd": 777,
        "device_serial": 888,
        "device_firmware": 999
    },
    "patient_data":
    {
        "weight": 56.0,
        "sBP": 0,
        "nation": "light",
        "personal_db_flush": 0,
        "dBP": 0,
        "gender": 0,
        "age": 27,
        "glucose": 0,
        "height": 1.78
    },
    "user_parameter":
    [
        {
            "value": "0",
            "name": "DiabetesType"
        },
        {
            "value": "5",
            "name": "BloodType"
        },
        {
            "value": "2",
            "name": "BloodRhFactor"
        },
        {
            "value": "1",
            "name": "Smoking"
        },
        {
            "value": "0",
            "name": "Drugs"
        }
    ],
    "ecg_data":
    [
        {
            "value": "qud/AKLnfwCa538AkOd/AITnfwB4538Aaud/AF3nfwBQ538ARed/ADrnfwAx538AKud/ACXnfwAj\n538AIud/ACPnfw",
            "name": "I"
        }
    ]
}
```

Формат данных при попадании в очередь на математику:

``` json
{
    "user_id": 3,
    "patient_id": 6,
    "staff_id": 1,
    "timestamp_without_time_zone": "2018-11-09 15:09:07",
    "time_zone": "+0300",
    "digest": "a96ed8d6e46f9c6d2f6ffffaf7d0524ebf4ae41bb3f4bee95f07598482a44f81",
    "patient_data": {
        "age": 18,
        "weight": 80.0,
        "glucose": 5,
        "gender": 1,
        "height": 1.7,
        "sBP": 120,
        "nation": "asian",
        "personal_db_flush": 0,
        "dBP": 80
    },
    "device_data": {
        "device_serial": 888,
        "atd": 777,
        "device_firmware": 999
    },
    "user_parameter": [
        {
            "name": "DiabetesType",
            "value": "1"
        },
        {
            "name": "BloodType",
            "value": "3"
        },
        {
            "name": "BloodRhFactor",
            "value": "0"
        },
        {
            "name": "Smoking",
            "value": "1"
        },
        {
            "name": "Drugs",
            "value": "0"
        }
    ],
    "personal_db": "/gIBAAAABwAAAP8IAwAAAEYxNgUAAABQdWxzZQQAAABHYWluBgAAAE5hdGlvbgwAAABEaWFiZXRl..",
    "ecg_data": [
        {
            "name": "I",
            "value": "CnCBANhvgQCkb4EAcW+BAD1vgQAJb4EA126BAKZugQB4boEATG6BACNugQD9bYEA2m2BALhtgQC..."
        }
    ]
}
```

Parameters:

- user_id - ID пользователя
- patient_id - ID пациента
- staff_id - ID медицинского персонала, можнет не присутствовать
- timestamp_without_time_zone - дата и время проведения измерения
- time_zone - временная зона проведения измерения
- digest - check сумма
- patient_data - данные пациента
- device_data - данные устройства
- user_parameter - параметры пациента
- personal_db - персональные данные пациента, возвращаются от математики
- ecg_data - ECG

[Menu](#kolibri-restful-api-manual)

---

### Remote Doctor

Набор API endpoints для манипуляции над данными удаленного доктора.

Methods:

|                **API Name**                                                           |**HTTP Method**|      **Description**                     |
| --------------------------------------------------------------------------------------|:-------------:|:-----------------------------------------|
| [api/remote_patient](#read-remote-doctor)                                             | GET           | Read Remote Doctor                       |
| [/api/remote-patient/[id]/unsubscribe](#delete-remote-doctor)                         | POST          | Delete Remote Doctor                     |
| [/api/remote-patient/[id]/declined](#reject-remote-doctor)                            | POST          | Reject Remote Doctor                     |
| [/api/remote-patient/approve](#approve-remote-doctor)                                 | POST          | Approve Remote Doctor                    |
| [/api/remote-patient/subscribe/qrcode](#read-ecg)                                     | GET           | Generate QR-code                         |

[Menu](#kolibri-restful-api-manual)

---

#### Read Remote Doctor

Получение данных удаленного доктора.

**Method**: `api/remote_patient`

HTTP request

> **GET** api/remote_patient

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_items": [{
        "_created": "2018-10-23 21:24:45",
        "_deleted": false,
        "_etag": "4dd9bd8ac20e92e1b4d83491d5bfca182e6eaa6a",
        "_id": 13,
        "_links": {
            "self": {
                "href": "remote_patient/13",
                "title": "Remote_patient"
            }
        },
        "_updated": "2018-10-23 21:24:53",
        "approved": true,
        "doctor_category": "Internal Medicine Specialist",
        "doctor_clinic_address": "2668 Pine Boulevard",
        "doctor_clinic_name": "American Medical Center",
        "doctor_clinic_phone": "(364) 913 9511",
        "doctor_email": "doctor@mail.test",
        "doctor_name": "Pamela Lynch",
        "doctor_phone": "(971) 252 2121",
        "doctor_science_degree": "Sc.D",
        "doctor_specialization": "Cardiothoracic anesthesiology",
        "patient_age": 62,
        "patient_birth_day": "1956-10-18",
        "patient_blood_type": 1,
        "patient_custom_diseases": null,
        "patient_diabetes": 0,
        "patient_drugs": false,
        "patient_email": "user@mail.test",
        "patient_gender": "male",
        "patient_height": 180.0,
        "patient_height_unit": "cm",
        "patient_id": 1,
        "patient_name": "Patric Burton",
        "patient_note": null,
        "patient_phone": "(370) 298 4962",
        "patient_race": 0,
        "patient_rh_factor": 1,
        "patient_smoking": false,
        "patient_weight": 80.0,
        "patient_weight_unit": "kg",
        "unviewed_measurements": 198
    }],
    "_links": {
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "remote_patient",
            "title": "remote_patient"
        }
    },
    "_meta": {
        "max_results": 25,
        "page": 1,
        "total": 1
    }
}
```

Fields:

|   **Field**               |**Type**|**Right**|     **Description**                                                                             |
|---------------------------|:------:|:-------:|:------------------------------------------------------------------------------------------------|
|*_items*                   |Object  | R       | Service objects, массив объектов типа Remote_patient, 0 элемент всегда относится к пользователю |
|*_links*                   |Object  | R       | Service objects                                                                                 |
|*_meta*                    |Object  | R       | Service objects                                                                                 |
|*_created*                 |string  | R       | Дата создания записи                                                                            |
|*_deleted*                 |string  | R       | Soft deleted                                                                                    |
|*_etag*                    |string  | R       | ETag or entity tag                                                                              |
|*_id*                      |string  | R       | Уникальный идентификатор записи                                                                 |
|*_updated*                 |string  | R       | Дата последнего обновления записи                                                               |
|*approved*                 |string  | R       | Показывает разрешение пользовотеля на доступ к личным данным                                    |
|*doctor_category*          |string  | R       | Относится к данным доктора, категория доктора                                                   |
|*doctor_clinic_address*    |string  | R       | Относится к данным доктора, адресс клиники                                                      |
|*doctor_clinic_name*       |string  | R       | Относится к данным доктора, название клиники                                                    |
|*doctor_clinic_phone*      |string  | R       | Относится к данным доктора, телефон клиники                                                     |
|*doctor_email*             |string  | R       | Относится к данным доктора, email доктора                                                       |
|*doctor_name*              |string  | R       | Относится к данным доктора, имя доктора                                                         |
|*doctor_phone*             |string  | R       | Относится к данным доктора, телефон доктора                                                     |
|*doctor_science_degree*    |string  | R       | Относится к данным доктора, научная степень                                                     |
|*doctor_specialization*    |string  | R       | Относится к данным доктора, специализация                                                       |
|*patient_age*              |string  | R       | Относится к данным пользователя (пациента), возраст                                             |
|*patient_birth_day*        |string  | R       | Относится к данным пользователя (пациента), дата рождения                                       |
|*patient_blood_type*       |string  | R       | Относится к данным пользователя (пациента), группа крови                                        |
|*patient_custom_diseases*  |string  | R/W     | Относится к данным пользователя (пациента), индивидуальные болезни                              |
|*patient_diabetes*         |string  | R       | Относится к данным пользователя (пациента), наличие диабета                                     |
|*patient_drugs*            |string  | R       | Относится к данным пользователя (пациента), употребление наркотических веществ                  |
|*patient_email*            |string  | R       | Относится к данным пользователя (пациента), email                                               |
|*patient_gender*           |string  | R       | Относится к данным пользователя (пациента), пол                                                 |
|*patient_height*           |string  | R       | Относится к данным пользователя (пациента), рост                                                |
|*patient_height_unit*      |string  | R       | Относится к данным пользователя (пациента), единицы измерения роста                             |
|*patient_id*               |string  | R       | Относится к данным пользователя (пациента), Patient ID                                          |
|*patient_name*             |string  | R       | Относится к данным пользователя (пациента), имя                                                 |
|*patient_note*             |string  | R/W     | Относится к данным пользователя (пациента), примечание                                          |
|*patient_phone*            |string  | R       | Относится к данным пользователя (пациента), номер телефона                                      |
|*patient_race*             |string  | R       | Относится к данным пользователя (пациента), раса                                                |
|*patient_rh_factor*        |string  | R       | Относится к данным пользователя (пациента), резус фактор крови                                  |
|*patient_smoking*          |string  | R       | Относится к данным пользователя (пациента), наличие вредной привычки курения                    |
|*patient_weight*           |string  | R       | Относится к данным пользователя (пациента), вес                                                 |
|*patient_weight_unit*      |string  | R       | Относится к данным пользователя (пациента), единицы измерения веса                              |
|*unviewed_measurements*    |string  | R       | Относится к данным пользователя (пациента), количество непросмотренных тестов доктором          |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/remote_patient ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

Вид данных до подтверждения разрешния на доступ к данным пользователя (пациента)

``` json
{
    "_items": [
        {
            "_created": "2018-10-23 21:24:45",
            "_deleted": false,
            "_etag": "4dd9bd8ac20e92e1b4d83491d5bfca182e6eaa6a",
            "_id": 13,
            "_links": {
                "self": {
                    "href": "remote_patient/13",
                    "title": "Remote_patient"
                }
            },
            "_updated": "2018-10-23 21:24:53",
            "approved": false,
            "doctor_category": "Internal Medicine Specialist",
            "doctor_clinic_address": "2668 Pine Boulevard",
            "doctor_clinic_name": "American Medical Center",
            "doctor_clinic_phone": "(364) 913 9511",
            "doctor_email": "doctor@mail.test",
            "doctor_phone": "(971) 252 2121",
            "doctor_science_degree": "Sc.D",
            "doctor_specialization": "Cardiothoracic anesthesiology",
            "patient_age": null,
            "patient_birth_day": null,
            "patient_blood_type": null,
            "patient_custom_diseases": null,
            "patient_diabetes": null,
            "patient_drugs": null,
            "patient_email": "user@mail.test",
            "patient_gender": "male",
            "patient_height": null,
            "patient_height_unit": null,
            "patient_id": null,
            "patient_name": "Patric Burton",
            "patient_note": null,
            "patient_phone": null,
            "patient_race": null,
            "patient_rh_factor": null,
            "patient_smoking": null,
            "patient_weight": null,
            "patient_weight_unit": null,
            "unviewed_measurements": null
        }
    ],
    "_links": {
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "remote_patient",
            "title": "remote_patient"
        }
    },
    "_meta": {
        "max_results": 25,
        "page": 1,
        "total": 1
    }
}

```

[Menu](#kolibri-restful-api-manual)

---

#### Delete Remote Doctor

Разорвать связь с удаленным доктором.

**Method**: `/api/remote-patient/[int:remote_patient_record_id]/unsubscribe`

Query parameters:

| **Parameters**           |   **Type**   |**Description**|
|--------------------------|:------------:|:--------------|
|*remote_patient_record_id*|    number    | ID записи     |

HTTP request

> **POST** /api/remote-patient/13/unsubscribe

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_status": "OK",
    "message": "success"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
https://kolibri.one/api/remote-patient/13/unsubscribe ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Reject Remote Doctor

Отклонить создание связи с удаленным доктором.

**Method**: `/api/remote-patient/[int:remote_patient_record_id]/declined`

Query parameters:

| **Parameters**           |   **Type**   |**Description**|
|--------------------------|:------------:|:--------------|
|*remote_patient_record_id*|    number    | ID записи     |

HTTP request

> **POST** api/remote-patient/15/declined

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_status": "OK",
    "message": "success"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v POST https://kolibri.one/api/remote-patient/15/declined ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Approve Remote Doctor

Подтвердить создание связи с удаленным доктором.

**Method**: `/api/remote-patient/approve`

HTTP request

> **POST** /api/remote-patient/approve

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_status": "OK",
    "message": "success"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v POST https://kolibri.one/api/remote-patient/approve ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

#### Generate QR-code

Создать QR-code для создания связи между пациентом и доктором.

**Method**: `/api/remote-patient/subscribe/qrcode`

HTTP request

> **GET** /api/remote-patient/subscribe/qrcode

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> NOTE: binary data not shown in terminal

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/remote-patient/subscribe/qrcode ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

### Remote Patients

Набор API endpoints для манипуляции над данными удаленного пациента.

Methods:

|                **API Name**                                                           |**HTTP Method**|      **Description**                     |
| --------------------------------------------------------------------------------------|:-------------:|:-----------------------------------------|
| [api/remote_patient](#read-remote-patients)                                           | GET           | Read remote patients                     |
| [/api/remote-patient/[id]](#update-remote-patient)                                    | PATCH         | Update Remote patient                    |
| [/api/remote-patient/[id]/subscribe](#subscribe-remote-patient)                       | POST          | Subscribe remote patient                 |
| [/api/remote-patient/[id]/unsubscribe](#delete-remote-patient)                        | POST          | Delete Remote patient                    |
| [/api/remote-patient/approve/[string:approve_key]](#approve-qr-code)                  | POST          | Approve QR-code                          |

[Menu](#kolibri-restful-api-manual)

---

#### Read remote patients

Получение данных удаленного пациента.

**Method**: `api/remote_patient`

HTTP request

> **GET** api/remote_patient

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_items": [{
        "_created": "2018-10-22 18:46:36",
        "_deleted": false,
        "_etag": "56f106b87111c15dc72b14d761e9b923a255a8a7",
        "_id": 7,
        "_links": {
            "self": {
                "href": "remote_patient/7",
                "title": "Remote_patient"
            }
        },
        "_updated": "2018-10-22 18:46:44",
        "approved": true,
        "doctor_category": "Internal Medicine Specialist",
        "doctor_clinic_address": "2668 Pine Boulevard",
        "doctor_clinic_name": "American Medical Center",
        "doctor_clinic_phone": "(364) 913 9511",
        "doctor_email": "doctor@mail.test",
        "doctor_name": "Pamela Lynch",
        "doctor_phone": "(971) 252 2121",
        "doctor_science_degree": "Sc.D",
        "doctor_specialization": "Cardiothoracic anesthesiology",
        "patient_age": 32,
        "patient_birth_day": "1986-07-08",
        "patient_blood_type": 5,
        "patient_custom_diseases": null,
        "patient_diabetes": 0,
        "patient_drugs": false,
        "patient_email": "ifcx@ppetw.com",
        "patient_gender": "male",
        "patient_height": 180.0,
        "patient_height_unit": "cm",
        "patient_id": 19,
        "patient_name": "User",
        "patient_note": null,
        "patient_phone": null,
        "patient_race": 0,
        "patient_rh_factor": 2,
        "patient_smoking": false,
        "patient_weight": 80.0,
        "patient_weight_unit": "kg",
        "unviewed_measurements": 189
    }, {
        "_created": "2018-10-16 19:40:15",
        "_deleted": false,
        "_etag": "4f0c9b29155524ec710f15eb9f145e9153409c23",
        "_id": 1,
        "_links": {
            "self": {
                "href": "remote_patient/1",
                "title": "Remote_patient"
            }
        },
        "_updated": "2018-10-23 20:21:37",
        "approved": true,
        "doctor_category": "Internal Medicine Specialist",
        "doctor_clinic_address": "2668 Pine Boulevard",
        "doctor_clinic_name": "American Medical Center",
        "doctor_clinic_phone": "(364) 913 9511",
        "doctor_email": "doctor@mail.test",
        "doctor_name": "Pamela Lynch",
        "doctor_phone": "(971) 252 2121",
        "doctor_science_degree": "Sc.D",
        "doctor_specialization": "Cardiothoracic anesthesiology",
        "patient_age": 32,
        "patient_birth_day": "1986-09-10",
        "patient_blood_type": 3,
        "patient_custom_diseases": "[{\"code\":\"E10.0\",\"description\":\"Type 1 diabetes mellitus. With coma.\"},{\"code\":\"E10.1\",\"description\":\"Type 1 diabetes mellitus. With ketoacidosis.\"}]",
        "patient_diabetes": 1,
        "patient_drugs": false,
        "patient_email": "remote_patient@mail.test",
        "patient_gender": "male",
        "patient_height": 170.0,
        "patient_height_unit": "cm",
        "patient_id": 7,
        "patient_name": "Clinton Simpson",
        "patient_note": null,
        "patient_phone": "(370) 223 4567",
        "patient_race": 0,
        "patient_rh_factor": 0,
        "patient_smoking": true,
        "patient_weight": 80.0,
        "patient_weight_unit": "kg",
        "unviewed_measurements": 0
    }, {
        "_created": "2018-10-25 12:15:02",
        "_deleted": false,
        "_etag": "218a0f76f0c1cede35e605f5895c3e76aa841692",
        "_id": 17,
        "_links": {
            "self": {
                "href": "remote_patient/17",
                "title": "Remote_patient"
            }
        },
        "_updated": "2018-10-25 12:15:11",
        "approved": true,
        "doctor_category": "Internal Medicine Specialist",
        "doctor_clinic_address": "2668 Pine Boulevard",
        "doctor_clinic_name": "American Medical Center",
        "doctor_clinic_phone": "(364) 913 9511",
        "doctor_email": "doctor@mail.test",
        "doctor_name": "Pamela Lynch",
        "doctor_phone": "(971) 252 2121",
        "doctor_science_degree": "Sc.D",
        "doctor_specialization": "Cardiothoracic anesthesiology",
        "patient_age": 62,
        "patient_birth_day": "1956-10-18",
        "patient_blood_type": 1,
        "patient_custom_diseases": null,
        "patient_diabetes": 0,
        "patient_drugs": false,
        "patient_email": "user@mail.test",
        "patient_gender": "male",
        "patient_height": 180.0,
        "patient_height_unit": "cm",
        "patient_id": 1,
        "patient_name": "Patric Burton",
        "patient_note": null,
        "patient_phone": "(370) 298 4962",
        "patient_race": 0,
        "patient_rh_factor": 1,
        "patient_smoking": false,
        "patient_weight": 80.0,
        "patient_weight_unit": "kg",
        "unviewed_measurements": 198
    }],
    "_links": {
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "remote_patient",
            "title": "remote_patient"
        }
    },
    "_meta": {
        "max_results": 25,
        "page": 1,
        "total": 3
    }
}
```

Fields:

|   **Field**               |**Type**|**Right**|     **Description**                                                                             |
|---------------------------|:------:|:-------:|:------------------------------------------------------------------------------------------------|
|*_items*                   |Object  | R       | Service objects, массив объектов типа Remote_patient, все доступные удаленные пациенты          |
|*_links*                   |Object  | R       | Service objects                                                                                 |
|*_meta*                    |Object  | R       | Service objects                                                                                 |
|*_created*                 |string  | R       | Дата создания записи                                                                            |
|*_deleted*                 |string  | R       | Soft deleted                                                                                    |
|*_etag*                    |string  | R       | ETag or entity tag                                                                              |
|*_id*                      |string  | R       | Уникальный идентификатор записи                                                                 |
|*_updated*                 |string  | R       | Дата последнего обновления записи                                                               |
|*approved*                 |string  | R       | Показывает разрешение пользовотеля на доступ к личным данным                                    |
|*doctor_category*          |string  | R       | Относится к данным доктора, категория доктора                                                   |
|*doctor_clinic_address*    |string  | R       | Относится к данным доктора, адресс клиники                                                      |
|*doctor_clinic_name*       |string  | R       | Относится к данным доктора, название клиники                                                    |
|*doctor_clinic_phone*      |string  | R       | Относится к данным доктора, телефон клиники                                                     |
|*doctor_email*             |string  | R       | Относится к данным доктора, email доктора                                                       |
|*doctor_name*              |string  | R       | Относится к данным доктора, имя доктора                                                         |
|*doctor_phone*             |string  | R       | Относится к данным доктора, телефон доктора                                                     |
|*doctor_science_degree*    |string  | R       | Относится к данным доктора, научная степень                                                     |
|*doctor_specialization*    |string  | R       | Относится к данным доктора, специализация                                                       |
|*patient_age*              |string  | R       | Относится к данным пользователя (пациента), возраст                                             |
|*patient_birth_day*        |string  | R       | Относится к данным пользователя (пациента), дата рождения                                       |
|*patient_blood_type*       |string  | R       | Относится к данным пользователя (пациента), группа крови                                        |
|*patient_custom_diseases*  |string  | R/W     | Относится к данным пользователя (пациента), индивидуальные болезни                              |
|*patient_diabetes*         |string  | R       | Относится к данным пользователя (пациента), наличие диабета                                     |
|*patient_drugs*            |string  | R       | Относится к данным пользователя (пациента), употребление наркотических веществ                  |
|*patient_email*            |string  | R       | Относится к данным пользователя (пациента), email                                               |
|*patient_gender*           |string  | R       | Относится к данным пользователя (пациента), пол                                                 |
|*patient_height*           |string  | R       | Относится к данным пользователя (пациента), рост                                                |
|*patient_height_unit*      |string  | R       | Относится к данным пользователя (пациента), единицы измерения роста                             |
|*patient_id*               |string  | R       | Относится к данным пользователя (пациента), Patient ID                                          |
|*patient_name*             |string  | R       | Относится к данным пользователя (пациента), имя                                                 |
|*patient_note*             |string  | R/W     | Относится к данным пользователя (пациента), примечание                                          |
|*patient_phone*            |string  | R       | Относится к данным пользователя (пациента), номер телефона                                      |
|*patient_race*             |string  | R       | Относится к данным пользователя (пациента), раса                                                |
|*patient_rh_factor*        |string  | R       | Относится к данным пользователя (пациента), резус фактор крови                                  |
|*patient_smoking*          |string  | R       | Относится к данным пользователя (пациента), наличие вредной привычки курения                    |
|*patient_weight*           |string  | R       | Относится к данным пользователя (пациента), вес                                                 |
|*patient_weight_unit*      |string  | R       | Относится к данным пользователя (пациента), единицы измерения веса                              |
|*unviewed_measurements*    |string  | R       | Относится к данным пользователя (пациента), количество непросмотренных тестов доктором          |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/remote_patient ^
authorization:"Bearer eyJpYXQiOjE1NDA0NzUwNTgsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcyMDExMDU4fQ.eyJsb2dpbiI6ImRvY3RvckBtYWlsLnRlc3QifQ"
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Update Remote patient -->

#### Update Remote patient

Изменение данных удаленного пациента.

**Method**: `api/remote_patient/[id]`

| **Parameters** |   **Type**   |**Description**                  |
|----------------|:------------:|:--------------------------------|
| *id*           |    number    | ID записи                       |

HTTP request

> **GET** api/remote_patient/13

Request body

``` json
{
    "patient_note": "Simple Text"
}
```

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-23 21:24:45",
    "_deleted": false,
    "_etag": "4d8ae8b6f4cad61f0098289a16da7a13bee53aa3",
    "_id": 13,
    "_links": {
        "self": {
            "href": "remote_patient/13",
            "title": "Remote_patient"
        }
    },
    "_status": "OK",
    "_updated": "2018-10-25 11:20:47"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v PATCH https://kolibri.one/api/remote_patient/13 ^
approved:=true ^
IF-Match:"4dd9bd8ac20e92e1b4d83491d5bfca182e6eaa6a" ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Subscribe remote patient -->

#### Subscribe remote patient

Подписаться на удаленного пациента.

**Method**: `/api/remote-patient/subscribe`

HTTP request

> **POST** /api/remote-patient/subscribe

Request body

> JSON representation

``` json
{
    "username": "user@mail.test"
}
```

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_status": "OK",
    "message": "success"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v POST https://kolibri.one/api/remote-patient/subscribe ^
username="user@mail.test" ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Delete remote patient -->

#### Delete remote patient

Удалить удаленного пациента.

**Method**: `/api/remote-patient/[int:remote_patient_record_id]/unsubscribe`

Query parameters:

| **Parameters**           |   **Type**   |**Description**|
|--------------------------|:------------:|:--------------|
|*remote_patient_record_id*|    number    | ID записи     |

HTTP request

> **POST** /api/remote-patient/13/unsubscribe

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_status": "OK",
    "message": "success"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
::http -v POST https://kolibri.one/api/remote-patient/13/unsubscribe ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Approve QR-code -->

#### Approve QR-code

Подтвердить создание связи с удаленным пациентом через QR-code.

**Method**: `/api/remote-patient/approve/[string:approve_key]`

Query parameters:

| **Parameters**           |   **Type**   |**Description**             |
|--------------------------|:------------:|:---------------------------|
|*approve_key*             |    string    | Ключ полученный из QR-code |

HTTP request

> **POST** /api/remote-patient/approve/eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_status": "OK",
    "message": "success"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
::http -v POST https://kolibri.one/api/remote-patient/approve/eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0 ^
authorization:"Bearer eyJpYXQiOjE1NDAzMDA5MzAsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxODM2OTMwfQ.eyJsb2dpbiI6InVzZXJAbWFpbC50ZXN0In0"
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Self Patients -->

### Self Patients

Набор API endpoints для манипуляции над данными пациентов.

Methods:

|                **API Name**                                   |**HTTP Method**|      **Description**                   |
| --------------------------------------------------------------|:-------------:|:---------------------------------------|
| [/api/patient/[patient_id]](#read-self-patient)               | GET           | Read Self Patient                      |
| [/api/patient](#read-self-patients-collections)               | GET           | Read Self Patients Collections         |
| [/api/patient](#create-self-patients)                         | POST          | Create Self Patients                   |
| [/api/patient/[patient_id]](#update-self-patients)            | PATCH         | Update Self Patients                   |
| [/api/patient/[patient_id]](#delete-self-patients)            | DELETE        | Delete Self Patients                   |

[Menu](#kolibri-restful-api-manual)

---

<!-- Read Self Patient -->

#### Read Self Patient

Получение данных пациента.

**Method**: `/api/patient/[patient_id]`

Query parameters

| **Parameters** |   **Type**   |       **Description**                              |
|----------------|:------------:|:---------------------------------------------------|
|  *patient_id*  |    number    | The unique identifier of the patient in the system |

HTTP request

> **GET** /api/patient/22

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-16 19:13:29",
    "_deleted": false,
    "_etag": "6133bbd4007c54790ed0a4906c4d8d82f9fe9fcc",
    "_id": 3,
    "_links": {
        "collection": {
            "href": "patient",
            "title": "patient"
        },
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "patient/3",
            "title": "Patient"
        }
    },
    "_staff_id": null,
    "_updated": "2018-10-16 19:13:29",
    "age": 87,
    "birth_day": "1931-01-01",
    "blood_type": 5,
    "custom_diseases": null,
    "diabetes": 0,
    "drugs": false,
    "executor": "Pamela Lynch",
    "full_name": "Wade Foster",
    "height": 160.0,
    "height_unit": "cm",
    "note": "",
    "phone": "(370) 298 3452",
    "race": 0,
    "responsible": "Pamela Lynch",
    "responsible_staff": null,
    "rh_factor": 0,
    "sex": "male",
    "smoking": false,
    "unviewed_measurements": 1,
    "weight": 90.0,
    "weight_unit": "kg"
}
```

Fields:

|   **Field**                  |**Type**|**Right**|     **Description**                                                                                        |
|------------------------------|:------:|:-------:|:-----------------------------------------------------------------------------------------------------------|
|*_created*                    |string  |R        |Дата создания записи                                                                                        |
|*_deleted*                    |bool    |R        |Soft delete                                                                                                 |
|*_etag*                       |string  |R        |ETag or entity tag                                                                                          |
|*_id*                         |number  |R        |Уникальный идентификатор профиля                                                                            |
|*_updated*                    |string  |R        |Дата последнего обновления записи                                                                           |
|*age*                         |number  |R        |Возраст                                                                                                     |
|*birth_day*                   |string  |R\W      |Дата рождения, в User Profile выставляется один раз и изменению не подлежит                                 |
|[*blood_type*](#bloodtype)    |number  |R\W      |Группа крови                                                                                                |
|*custom_diseases*             |string  |R\W      |Индивидуальные болезни, актуально для Corporate Plan                                                        |
|*diabetes*                    |number  |R\W      |Наличие диабета                                                                                             |
|*drugs*                       |bool    |R\W      |Наличие наркотической зависимости                                                                           |
|*executor*                    |string  |R        |Создатель профиля, актуально для Corporate Plan                                                             |
|*full_name*                   |string  |R\W      |Полное имя, актуально для Corporate Plan                                                                    |
|*height*                      |number  |R\W      |Рост                                                                                                        |
|[*height_unit*](#heightunits) |string  |R\W      |Единицы измерения роста                                                                                     |
|*note*                        |string  |R\W      |Заметки, актуально для Corporate Plan                                                                       |
|*phone*                       |string  |R\W      |Номер телефона                                                                                              |
|[*race*](#race)               |number  |R\W      |Раса                                                                                                        |
|*responsible*                 |string  |R        |Ответственный, актуально для Corporate Plan                                                                 |
|*responsible_staff*           |string  |R        |Ответственный Medical Staff, актуально для Corporate Plan                                                   |
|[*rh_factor*](#bloodrhfactor) |number  |R\W      |Резус фактор                                                                                                |
|[*sex*](#gender)              |string  |R\W      |Пол                                                                                                         |
|*smoking*                     |bool    |R\W      |Наличие табачной зависимости                                                                                |
|*unviewed_measurements*       |number  |R        |Количество непросмотренных измерений, актуально для Corporate Plan                                          |
|*weight*                      |number  |R\W      |Вес                                                                                                         |
|[*weight_unit*](#weightunits) |string  |R\W      |Единицы измерения веса                                                                                      |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/patient/3 ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Read Self Patients Collections -->

#### Read Self Patients Collections

Получение коллекции данных пациентов.

**Method**: `/api/patient`

HTTP request

> **GET** /api/patient

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_items": [{
        "_created": "2018-10-16 19:13:29",
        "_deleted": false,
        "_etag": "6133bbd4007c54790ed0a4906c4d8d82f9fe9fcc",
        "_id": 3,
        "_links": {
            "self": {
                "href": "patient/3",
                "title": "Patient"
            }
        },
        "_staff_id": null,
        "_updated": "2018-10-16 19:13:29",
        "age": 87,
        "birth_day": "1931-01-01",
        "blood_type": 5,
        "custom_diseases": null,
        "diabetes": 0,
        "drugs": false,
        "executor": "Pamela Lynch",
        "full_name": "Wade Foster",
        "height": 160.0,
        "height_unit": "cm",
        "note": "",
        "phone": "(370) 298 3452",
        "race": 0,
        "responsible": "Pamela Lynch",
        "responsible_staff": null,
        "rh_factor": 0,
        "sex": "male",
        "smoking": false,
        "unviewed_measurements": 1,
        "weight": 90.0,
        "weight_unit": "kg"
    }, {
        "_created": "2018-10-16 19:20:32",
        "_deleted": false,
        "_etag": "bd8292eb46eeb2e3a4ec1dd90cdfc8fe3b80d018",
        "_id": 5,
        "_links": {
            "self": {
                "href": "patient/5",
                "title": "Patient"
            }
        },
        "_staff_id": 1,
        "_updated": "2018-10-16 19:20:57",
        "age": 52,
        "birth_day": "1966-07-07",
        "blood_type": 5,
        "custom_diseases": "[{\"code\":\"A00.0\",\"description\":\"Cholera. Cholera due to Vibrio cholerae 01, biovar cholerae.\"}]",
        "diabetes": 0,
        "drugs": false,
        "executor": "Christopher S. Dewar",
        "full_name": "Vivian D. Volz",
        "height": 170.0,
        "height_unit": "cm",
        "note": "Simple note's",
        "phone": "(370) 999 5678",
        "race": 2,
        "responsible": "Christopher S. Dewar",
        "responsible_staff": 1,
        "rh_factor": 0,
        "sex": "female",
        "smoking": false,
        "unviewed_measurements": 0,
        "weight": 55.0,
        "weight_unit": "kg"
    }, {
        "_created": "2018-10-16 19:26:16",
        "_deleted": false,
        "_etag": "55b6cedb24e731cb30bd238ee2a1b18c2cec7ff8",
        "_id": 6,
        "_links": {
            "self": {
                "href": "patient/6",
                "title": "Patient"
            }
        },
        "_staff_id": 1,
        "_updated": "2018-10-24 22:34:20",
        "age": 18,
        "birth_day": "2000-02-18",
        "blood_type": 3,
        "custom_diseases": "[{\"code\":\"A15.1\",\"description\":\"Respiratory tuberculosis, bacteriologically and histologically confirmed. Tuberculosis of lung, confirmed by culture only.\"},{\"code\":\"A15.2\",\"description\":\"Respiratory tuberculosis, bacteriologically and histologically confirmed. Tuberculosis of lung, confirmed histologically.\"},{\"code\":\"E10.0\",\"description\":\"Type 1 diabetes mellitus. With coma.\"}]",
        "diabetes": 1,
        "drugs": false,
        "executor": "Pamela Lynch",
        "full_name": "Michael Howard",
        "height": 170.0,
        "height_unit": "cm",
        "note": "Simple Doctor Note's",
        "phone": "(370) 298 1213",
        "race": 1,
        "responsible": "Christopher S. Dewar",
        "responsible_staff": 1,
        "rh_factor": 0,
        "sex": "male",
        "smoking": true,
        "unviewed_measurements": 1,
        "weight": 80.0,
        "weight_unit": "kg"
    }],
    "_links": {
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "patient",
            "title": "patient"
        }
    },
    "_meta": {
        "max_results": 25,
        "page": 1,
        "total": 3
    }
}
```

Fields:

|   **Field**               |**Type**|**Right**|     **Description**                                                                             |
|---------------------------|:------:|:-------:|:------------------------------------------------------------------------------------------------|
|*_items*                   |Object  | R       | Service objects, массив объектов типа Patient                                                   |
|*_links*                   |Object  | R       | Service objects                                                                                 |
|*_meta*                    |Object  | R       | Service objects                                                                                 |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/patient ^
authorization:"Bearer eyJpYXQiOjE1NDA0NzUwNTgsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcyMDExMDU4fQ.eyJsb2dpbiI6ImRvY3RvckBtYWlsLnRlc3QifQ"
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Create Self Patients -->

#### Create Self Patients

Создание пациента.

**Method**: `/api/patient`

HTTP request

> **POST** /api/patient

Request body

> JSON representation

``` json
{
    "birth_day": "1986-07-07",
    "blood_type": 2,
    "diabetes": 0,
    "drugs": false,
    "full_name": "John Peace",
    "height": 180,
    "height_unit": "cm",
    "note": "",
    "phone": "(370) 298 4962",
    "race": 0,
    "rh_factor": 0,
    "sex": "male",
    "smoking": true,
    "weight": 80,
    "weight_unit": "kg"
}
```

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-25 15:00:36",
    "_deleted": false,
    "_etag": "f6e63b74c902cd2fb7a6c07ef7fc75ceb65b3ecd",
    "_id": 36,
    "_links": {
        "self": {
            "href": "patient/36",
            "title": "Patient"
        }
    },
    "_status": "OK",
    "_updated": "2018-10-25 15:00:36"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v POST https://kolibri.one/api/patient ^
birth_day="1986-07-07" ^
blood_type:=2 ^
diabetes:=0 ^
drugs:=false ^
full_name="John Peace" ^
height:=180 ^
height_unit="cm" ^
note="" ^
phone="(370) 298 4962" ^
race:=0 ^
rh_factor:=0 ^
sex="male" ^
smoking:=true ^
weight:=80 ^
weight_unit="kg" ^
authorization:"Bearer eyJpYXQiOjE1NDA0NzUwNTgsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcyMDExMDU4fQ.eyJsb2dpbiI6ImRvY3RvckBtYWlsLnRlc3QifQ"
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Update Self Patients -->

#### Update Self Patients

Изменение данных пациента.

**Method**: `/api/patient/[id]`

| **Parameters** |   **Type**   |**Description**                  |
|----------------|:------------:|:--------------------------------|
| *id*           |    string    | ID записи                       |

HTTP request

> **PATCH** /api/patient/3

HTTP request header

> IF-Match:"d4d9f0f7afe5a1bd87f135ac804f0c5d024a0d05"

Request body

> JSON representation

``` json
{
    "birth_day": "1986-02-23",
    "blood_type": 2,
    "height": 180,
    "phone": "(561) 555 55 55",
    "race": 1,
    "rh_factor": 1,
    "sex": "male",
    "weight": 90
}
```

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-22 15:24:15",
    "_deleted": false,
    "_etag": "419a838fb929715e4f59467854025755e8b48056",
    "_id": 22,
    "_links": {
        "self": {
            "href": "patient/3",
            "title": "Patient"
        }
    },
    "_status": "OK",
    "_updated": "2018-10-22 20:36:48"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v PATCH https://kolibri.one/api/patient/3 ^
blood_type:=2 ^
birth_day="1986-02-23" ^
height:=180 ^
phone="(561) 555 55 55" ^
race:=1 ^
rh_factor:=1 ^
sex="male" ^
weight:=90 ^
IF-Match:"17935586e8da6e75358f748c6ab7986b59117566" ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

Добавление разрешений для мед. персонала

> responsible_staff = staff_id from Model MedicalStaff -> _id

Request body

> JSON representation

``` json
{
    "responsible_staff": 1
}
```

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-22 15:24:15",
    "_deleted": false,
    "_etag": "419a838fb929715e4f59467854025755e8b48056",
    "_id": 22,
    "_links": {
        "self": {
            "href": "patient/6",
            "title": "Patient"
        }
    },
    "_status": "OK",
    "_updated": "2018-10-22 20:36:48"
}
```

Sample

``` bash
http -v PATCH https://kolibri.one/api/patient/6 ^
responsible_staff:=1 ^
IF-Match:"af70a0f8f2e9b19f4b113ce25ae668fd12ae37b7" ^
authorization:"Bearer eyJhbGciOiJIUzI1NiIsImlhdCI6MTU0MzIzMDkxMywiZXhwIjoxNTc0NzY2OTEzfQ.eyJsb2dpbiI6ImRvY3RvckBtYWlsLnRlc3QifQ"
```


[Menu](#kolibri-restful-api-manual)

---

<!-- Delete Self Patients -->

#### Delete Self Patients

Удаление данных пациента.

**Method**: `/api/patient/[patient_id]`

| **Parameters** |   **Type**   |**Description**                  |
|----------------|:------------:|:--------------------------------|
| *id*           |    string    | ID записи                       |

HTTP request

> **DELETE** /api/patient/36

Request body

> The request body must be empty.

Query parameters:

| **Parameters** |   **Type**   |**Description**|
|----------------|:------------:|:--------------|
|  *id*          |    number    | Patient ID    |

Response body

If successful, the response body contains data with the following structure:

> The Response body must be empty.

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v DELETE https://kolibri.one/api/patient/36 ^
IF-Match:"f6e63b74c902cd2fb7a6c07ef7fc75ceb65b3ecd" ^
authorization:"Bearer eyJpYXQiOjE1NDA0NzUwNTgsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcyMDExMDU4fQ.eyJsb2dpbiI6ImRvY3RvckBtYWlsLnRlc3QifQ"
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Medical Staff -->

### Medical Staff

Набор API endpoints для манипуляции над данными медицинского персонала.

Methods:

|                **API Name**                                   |**HTTP Method**|      **Description**                   |
| --------------------------------------------------------------|:-------------:|:---------------------------------------|
| [/api/medical_staff/[id]](#read-medical-staff)                | GET           | Read Medical Staff                     |
| [/api/medical_staff](#read-medical-staff-collections)         | GET           | Read Medical Staff Collections         |
| [/api/medical_staff](#create-medical-staff)                   | POST          | Create Medical Staff                   |
| [/api/medical_staff/[id]](#update-medical-staff)              | PATCH         | Update Medical Staff                   |
| [/api/medical_staff/[id]](#delete-medical-staff)              | DELETE        | Delete Medical Staff                   |

[Menu](#kolibri-restful-api-manual)

---

<!-- Read Medical Staff -->

#### Read Medical Staff

Получение данных медицинского персонала.

**Method**: `/api/medical_staff/[staff_id]`

Query parameters

| **Parameters** |   **Type**   |**Description**|
|----------------|:------------:|:--------------|
|  *staff_id*    |    number    | ID записи     |

HTTP request

> **GET** /api/medical_staff/1

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-16 19:17:07",
    "_deleted": false,
    "_doctor_id": 3,
    "_etag": "b006a2c3c49870d2b3f77c344938857638d33c57",
    "_id": 1,
    "_links": {
        "collection": {
            "href": "medical_staff",
            "title": "medical_staff"
        },
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "medical_staff/1",
            "title": "Medical_staff"
        }
    },
    "_staff_id": 4,
    "_updated": "2018-10-16 19:19:48",
    "exist_patient": 3,
    "failed_tests": 0,
    "free_patients": 10,
    "free_patients_left": 7,
    "free_tests": 10,
    "free_tests_left": 10,
    "full_name": "Christopher S. Dewar",
    "language": "en",
    "login_email": "staff@mail.test",
    "phone": "(370) 124 7834",
    "sex": "male",
    "successful_test": 0,
    "test_units": "mmol",
    "unviewed_measurements": 3,
    "user_type": 4
}
```

Fields:

|   **Field**                  |**Type**|**Right**|     **Description**                                                                                        |
|------------------------------|:------:|:-------:|:-----------------------------------------------------------------------------------------------------------|
|*_created*                    |string  |R        |Дата создания записи                                                                                        |
|*_deleted*                    |bool    |R        |Soft delete                                                                                                 |
|*_etag*                       |string  |R        |ETag or entity tag                                                                                          |
|*_id*                         |number  |R        |Уникальный идентификатор профиля                                                                            |
|*_updated*                    |string  |R        |Дата последнего обновления записи                                                                           |
|*_doctor_id*                  |number  |R        |ID пользователя типа доктор (user_id)                                                                       |
|*_staff_id*                   |number  |R        |ID пользователя типа staff (user_id)                                                                        |
|*exist_patient*               |number  |R        |Количество пациентов                                                                                        |
|*failed_tests*                |number  |R        |Количество неверных измерений                                                                               |
|*free_patients*               |number  |R        |Количество бесплатных пациентов всего                                                                       |
|*free_patients_left*          |number  |R        |Количество доступных бесплатных пациентов                                                                   |
|*free_tests*                  |number  |R        |Количество бесплатных измерений                                                                             |
|*free_tests_left*             |number  |R        |Количество доступных измерений                                                                              |
|*full_name*                   |string  |R        |Полное имя                                                                                                  |
|*language*                    |string  |R        |языковой пакет                                                                                              |
|*login_email*                 |string  |R        |email                                                                                                       |
|*phone*                       |string  |R        |номер телефона                                                                                              |
|*sex*                         |string  |R        |пол                                                                                                         |
|*successful_test*             |number  |R        |Количество верных измерений                                                                                 |
|*test_units*                  |string  |R        |единицы измерений                                                                                           |
|*unviewed_measurements*       |number  |R        |Количество непросмотренных измерений                                                                        |
|*user_type*                   |number  |R        |Тип пользователя                                                                                            |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/medical_staff/1 ^
authorization:"Bearer eyJpYXQiOjE1NDA0NzUwNTgsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcyMDExMDU4fQ.eyJsb2dpbiI6ImRvY3RvckBtYWlsLnRlc3QifQ"
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Read Medical Staff Collection -->

#### Read Medical Staff Collection

Получение коллекции данных медицинского персонала.

**Method**: `/api/medical_staff`

HTTP request

> **GET** /api/medical_staff

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_items": [{
        "_created": "2018-10-16 19:17:07",
        "_deleted": false,
        "_doctor_id": 3,
        "_etag": "b006a2c3c49870d2b3f77c344938857638d33c57",
        "_id": 1,
        "_links": {
            "self": {
                "href": "medical_staff/1",
                "title": "Medical_staff"
            }
        },
        "_staff_id": 4,
        "_updated": "2018-10-16 19:19:48",
        "exist_patient": 3,
        "failed_tests": 0,
        "free_patients": 10,
        "free_patients_left": 7,
        "free_tests": 10,
        "free_tests_left": 10,
        "full_name": "Christopher S. Dewar",
        "language": "en",
        "login_email": "staff@mail.test",
        "phone": "(370) 124 7834",
        "sex": "male",
        "successful_test": 0,
        "test_units": "mmol",
        "unviewed_measurements": 3,
        "user_type": 4
    }, {
        "_created": "2018-10-16 20:12:44",
        "_deleted": false,
        "_doctor_id": 3,
        "_etag": "fe5b6dd014212d58f6467f2454111e602e49ca26",
        "_id": 2,
        "_links": {
            "self": {
                "href": "medical_staff/2",
                "title": "Medical_staff"
            }
        },
        "_staff_id": 6,
        "_updated": "2018-10-16 20:15:07",
        "exist_patient": 3,
        "failed_tests": 0,
        "free_patients": 10,
        "free_patients_left": 7,
        "free_tests": 10,
        "free_tests_left": 10,
        "full_name": "Carl C. Finley",
        "language": "en",
        "login_email": "ybxx@hezll.com",
        "phone": "(370) 298 0976",
        "sex": "male",
        "successful_test": 0,
        "test_units": "mmol",
        "unviewed_measurements": 0,
        "user_type": 4
    }],
    "_links": {
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "medical_staff",
            "title": "medical_staff"
        }
    },
    "_meta": {
        "max_results": 25,
        "page": 1,
        "total": 2
    }
}
```

Fields:

|   **Field**               |**Type**|**Right**|     **Description**                                                                             |
|---------------------------|:------:|:-------:|:------------------------------------------------------------------------------------------------|
|*_items*                   |Object  | R       | Service objects, массив объектов типа Medical_Staff                                             |
|*_links*                   |Object  | R       | Service objects                                                                                 |
|*_meta*                    |Object  | R       | Service objects                                                                                 |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/medical_staff ^
authorization:"Bearer eyJpYXQiOjE1NDA0NzUwNTgsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcyMDExMDU4fQ.eyJsb2dpbiI6ImRvY3RvckBtYWlsLnRlc3QifQ"
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Create Medical Staff -->

#### Create Medical Staff

Создание медицинского персонала.

**Method**: `/api/medical_staff`

HTTP request

> **POST** /api/medical_staff

Request body

> JSON representation

``` json
{
    "full_name": "Raymond M. McGee",
    "login_email": "dfyx@e.wupics.com",
    "phone": "(370) 298 4962",
    "sex": "male"
}
```

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-25 15:38:13",
    "_deleted": false,
    "_etag": "fae95de6539b1c92007a7934bf007464aea39ebf",
    "_id": 5,
    "_links": {
        "self": {
            "href": "medical_staff/5",
            "title": "Medical_staff"
        }
    },
    "_status": "OK",
    "_updated": "2018-10-25 15:38:13"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v POST https://kolibri.one/api/medical_staff ^
full_name="Raymond M. McGee" ^
login_email="dfyx@e.wupics.com" ^
phone="(370) 298 4962" ^
sex="male" ^
authorization:"Bearer eyJpYXQiOjE1NDA0NzUwNTgsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcyMDExMDU4fQ.eyJsb2dpbiI6ImRvY3RvckBtYWlsLnRlc3QifQ.eajgRyAl1LzzNJNfAJI0RQtId-cli0X_4PA9O0qkbfU"
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Update Medical Staff -->

#### Update Medical Staff

Изменение данных медицинского персонала.

**Method**: `/api/medical_staff/[id]`

Query parameters

| **Parameters** |   **Type**   |**Description**|
|----------------|:------------:|:--------------|
|*id*            |    number    | ID записи     |

HTTP request

> **PATCH** /api/medical_staff/4

HTTP request header

> IF-Match:"d4d9f0f7afe5a1bd87f135ac804f0c5d024a0d05"

Request body

> JSON representation

``` json
{
    "full_name": "John Peace",
    "sex": "female"
}
```

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-25 15:35:22",
    "_deleted": false,
    "_etag": "b82c813d86495710645f1a4f37e87994bdcc57de",
    "_id": 4,
    "_links": {
        "self": {
            "href": "medical_staff/4",
            "title": "Medical_staff"
        }
    },
    "_status": "OK",
    "_updated": "2018-10-25 15:52:03"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v PATCH https://kolibri.one/api/medical_staff/4 ^
full_name="John Peace" ^
sex="female" ^
IF-Match:"b982a3b04ae1203c82fa83f383046fd34fc8fdb5" ^
authorization:"Bearer eyJpYXQiOjE1NDA0NzUwNTgsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcyMDExMDU4fQ.eyJsb2dpbiI6ImRvY3RvckBtYWlsLnRlc3QifQ"
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Delete Medical Staff -->

#### Delete Medical Staff

Удаление данных медицинского персонала.

**Method**: `/api/medical_staff/[id]`

Query parameters:

| **Parameters** |   **Type**   |**Description**   |
|----------------|:------------:|:-----------------|
|  *id*          |    number    | Medical Staff ID |

HTTP request

> **DELETE** /api/medical_staff/5

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> The Response body must be empty.

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v DELETE https://kolibri.one/api/medical_staff/5 ^
IF-Match:"fae95de6539b1c92007a7934bf007464aea39ebf" ^
authorization:"Bearer eyJpYXQiOjE1NDA0NzUwNTgsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcyMDExMDU4fQ.eyJsb2dpbiI6ImRvY3RvckBtYWlsLnRlc3QifQ"
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Medical Staff Permission -->

#### Medical Staff Permission

Предоставление доступа медицинского персонала к пациенту.

**Method**: `/api/patient/[patient_id]`

Query parameters

| **Parameters** |   **Type**   |**Description**|
|----------------|:------------:|:--------------|
|*patient_id*    |    number    | ID записи     |

HTTP request

> **PATCH** /api/patient/3

HTTP request header

> IF-Match:"d4d9f0f7afe5a1bd87f135ac804f0c5d024a0d05"

Request body

> JSON representation

Для назначения ответственности

``` json
{
    "responsible_staff": 4
}
```

Для снятия ответственности

``` json
{
    "responsible_staff": null
}
```

responsible_staff - Значение модели medical_staff._id

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-22 15:24:15",
    "_deleted": false,
    "_etag": "419a838fb929715e4f59467854025755e8b48056",
    "_id": 22,
    "_links": {
        "self": {
            "href": "patient/3",
            "title": "Patient"
        }
    },
    "_status": "OK",
    "_updated": "2018-10-22 20:36:48"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v PATCH https://kolibri.one/api/patient/3 ^
responsible_staff:=4 ^
IF-Match:"17935586e8da6e75358f748c6ab7986b59117566" ^
authorization:"Bearer eyJpYXQiOjE1NDAyMDQ0MjEsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcxNzQwNDIxfQ.eyJsb2dpbiI6ImxnYXhAbWFpbGVkLnJvIn0"
```

[Menu](#kolibri-restful-api-manual)

---

<!-- Staff -->

### Staff

Набор API endpoints для манипуляции над данными собственного профиля медицинским персоналом.

Methods:

|                **API Name**                                   |**HTTP Method**|      **Description**                   |
| --------------------------------------------------------------|:-------------:|:---------------------------------------|
| [/api/medical_staff](#staff-profile)                          | GET           | Read Medical Staff Profile             |
| [/api/medical_staff/[id]](#update-staff-profile)              | PATCH         | Update Medical Staff                   |

[Menu](#kolibri-restful-api-manual)

---

<!-- Staff Profile -->

#### Staff Profile

Получение данных профиля.

**Method**: `/api/medical_staff`

HTTP request

> **GET** /api/medical_staff

Request body

> The request body must be empty.

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_items": [
        {
            "_created": "2018-10-16 19:17:07",
            "_deleted": false,
            "_doctor_id": 3,
            "_etag": "76be450033ac551dde9a6eee8130b0ffc9fbc635",
            "_id": 1,
            "_links": {
                "self": {
                    "href": "medical_staff/1",
                    "title": "Medical_staff"
                }
            },
            "_staff_id": 4,
            "_updated": "2018-10-26 13:13:01",
            "bonus_measurement": 30,
            "bonus_patient": 30,
            "exist_patient": 3,
            "failed_tests": 0,
            "free_patients": 10,
            "free_patients_left": 7,
            "free_tests": 10,
            "free_tests_left": 10,
            "full_name": "Christopher S. Dewar",
            "language": "en",
            "login_email": "staff@mail.test",
            "phone": "(370) 124 7834",
            "sex": "male",
            "successful_test": 0,
            "test_units": "mmol",
            "unviewed_measurements": 3,
            "user_type": 4
        }
    ],
    "_links": {
        "parent": {
            "href": "/",
            "title": "home"
        },
        "self": {
            "href": "medical_staff",
            "title": "medical_staff"
        }
    },
    "_meta": {
        "max_results": 25,
        "page": 1,
        "total": 1
    }
}
```

Fields:

|   **Field**               |**Type**|**Right**|     **Description**                                                                             |
|---------------------------|:------:|:-------:|:------------------------------------------------------------------------------------------------|
|*_items*                   |Object  | R       | Service objects, массив объектов типа Medical_Staff, 0 элемент всегда личный профиль            |
|*_links*                   |Object  | R       | Service objects                                                                                 |
|*_meta*                    |Object  | R       | Service objects                                                                                 |
|*_created*                 |string  | R       | Дата создания записи                                                                            |
|*_deleted*                 |bool    | R       | Soft delete                                                                                     |
|*_etag*                    |string  | R       | ETag or entity tag                                                                              |
|*_id*                      |number  | R       | Уникальный идентификатор профиля                                                                |
|*_updated*                 |string  | R       | Дата последнего обновления записи                                                               |
|*_doctor_id*               |number  | R       | ID пользователя типа доктор (user_id)                                                           |
|*_staff_id*                |number  | R       | ID пользователя типа staff (user_id)                                                            |
|*bonus_measurement*        |number  | R       | Количество бонусных измерений                                                                   |
|*bonus_patient*            |number  | R       | Количество бонусных пациентов                                                                   |
|*exist_patient*            |number  | R       | Количество пациентов                                                                            |
|*failed_tests*             |number  | R       | Количество неверных измерений                                                                   |
|*free_patients*            |number  | R       | Количество бесплатных пациентов всего                                                           |
|*free_patients_left*       |number  | R       | Количество доступных бесплатных пациентов                                                       |
|*free_tests*               |number  | R       | Количество бесплатных измерений                                                                 |
|*free_tests_left*          |number  | R       | Количество доступных измерений                                                                  |
|*full_name*                |string  | R       | Полное имя                                                                                      |
|*language*                 |string  | R/W     | языковой пакет                                                                                  |
|*login_email*              |string  | R       | email                                                                                           |
|*phone*                    |string  | R/W     | номер телефона                                                                                  |
|*sex*                      |string  | R       | пол                                                                                             |
|*successful_test*          |number  | R       | Количество верных измерений                                                                     |
|*test_units*               |string  | R/W     | единицы измерений                                                                               |
|*unviewed_measurements*    |number  | R       | Количество непросмотренных измерений                                                            |
|*user_type*                |number  | R       | Тип пользователя                                                                                |

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v GET https://kolibri.one/api/medical_staff/ ^
authorization:"Bearer eyJpYXQiOjE1NDA1NTk1NTMsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcyMDk1NTUzfQ.eyJsb2dpbiI6InN0YWZmQG1haWwudGVzdCJ9"
```

---

<!-- Update Staff profile -->

#### Update Staff profile

Изменение данных профиля.

**Method**: `/api/medical_staff/[id]`

Query parameters

| **Parameters** |   **Type**   |**Description**|
|----------------|:------------:|:--------------|
|  *id*          |    number    | ID записи     |

HTTP request

> **PATCH** /api/medical_staff/1

HTTP request header

> IF-Match:"d4d9f0f7afe5a1bd87f135ac804f0c5d024a0d05"

Request body

> JSON representation

``` json
{
    "language": "en",
    "phone": "(370) 124 7834",
    "test_units": "mmol"
}
```

В случае смены пароля

> JSON representation

``` json
{
    "_pass_hash": "password",
    "password": "password"
}
```

В случае смены email

> JSON representation

``` json
{
    "login_email":"staff1@mail.test",
    "password":"password"
}
```

Response body

If successful, the response body contains data with the following structure:

> JSON representation

``` json
{
    "_created": "2018-10-16 19:17:07",
    "_deleted": false,
    "_etag": "76be450033ac551dde9a6eee8130b0ffc9fbc635",
    "_id": 1,
    "_links": {
        "self": {
            "href": "medical_staff/1",
            "title": "Medical_staff"
        }
    },
    "_status": "OK",
    "_updated": "2018-10-26 13:13:01"
}
```

Authorization Scopes:

[Access Key Authentication](#app-authentification)

Sample

``` bash
http -v PATCH https://kolibri.one/api/medical_staff/1 ^
language="en" ^
phone="(370) 124 7834" ^
test_units="mmol" ^
IF-Match:"b3de261de1658ddf60d17b2825f86c5459b95736" ^
authorization:"Bearer eyJpYXQiOjE1NDA1NTk1NTMsImFsZyI6IkhTMjU2IiwiZXhwIjoxNTcyMDk1NTUzfQ.eyJsb2dpbiI6InN0YWZmQG1haWwudGVzdCJ9"
```

---

<!-- SSE Notification -->

### SSE Notification

Получение уведомлений по каналу SSE.

**Method**: `/api/sse_notification?channel=user:[user_id]`

**Method**: `/api/sse_notification?channel=staff:[staff_id]`

**user_id** - [User](#read-user) и соответствует полю `_id`

**staff_id** - [MedicalStaff](#read-medical-staff) и соответствует полю `_id`.

SSE Chanel Types

``` python
SSE_REMOTE_PATIENT      = "sse_remote_patient"      # 'remote_patient'
SSE_MEASUREMENT         = "sse_measurement"         # 'measurement'
SSE_REMOTE_MEASUREMENT  = "sse_remote_measurement"  # 'remote-measurement'
SSE_BILLING             = "sse_billing"             # 'billing'
SSE_PATIENT             = "sse_patient"             # 'patient'
```

SSE_REMOTE_PATIENT

Types: user.

> SUBSCRIBE

Отправляется удаленному пациенту в случае отправки доктором запрос на подключение.

``` json
{
    "type": "subscribe"
    ,"doctor_name": "Pamela Lynch"
    ,"remote_patient_record": 1
}
```

> APPROVE

Отправляется удаленному доктору в случае подтверждении пациентом запроса на подключение.

``` json
{
    "type": "approve"
    ,"patient_name": "Patric Burton"
    ,"remote_patient_record": 1
}
```

> QR-CODE APPROVE

Отправляется удаленному доктору и пациентом в случае подтверждении QR-Code.

``` json
{
    "type": "qrcode approve"
    ,"patient_name": "Patric Burton"
    ,"doctor_name": "Pamela Lynch"
    ,"remote_patient_record": 1
}
```

> DOCTOR UNSUBSCRIBE

Отправляется пациенту в случае отписки доктора.

``` json
{
    "type": "doctor unsubscribe"
    ,"doctor_name": "Pamela Lynch"
}
```

> PATIENT UNSUBSCRIBE

Отправляется доктору в случае отписки пациента.

``` json
{
    "type": "patient unsubscribe"
    ,"patient_name": "Patric Burton"
    ,"remote_patient_record": 1
}
```

> PATIENT DECLINED

Отправляется доктору в случае отклонения запроса пациентом.

``` json
{
    "type": "patient declined"
    ,"patient_name": "Patric Burton"
    ,"remote_patient_record": 1
}
```

SSE_MEASUREMENT

Отправляется пользователю в случае проведения измерения.

Types: user, staff.

``` json
{
    "id": 1
    ,"num": 1
    ,"patient_id": 1
    ,"patient_name": "Patric Burton"
    ,"succeeded": true
    ,"gender": "male"
    ,"timestamp": "2018-10-22 12:00:00"
}
```

SSE_REMOTE_MEASUREMENT

Отправляется доктору в случае проведения удаленным пациентом измерения.

Types: user.

``` json
{
    "id": 1
    ,"num": 1
    ,"patient_id": 6
    ,"patient_name": "Patric Burton"
    ,"succeeded": true
    ,"gender": "male"
    ,"timestamp": "2018-10-22 12:00:00"
    ,"remote_user_id": 1
}
```

SSE_BILLING

Отправляется при манипуляциях с балансом.

Types: user.

``` json
{
    "message": "Refund after upgrading the plan",
    "balance": 20.0,
    "currency": "USD"
}
```

SSE_PATIENT

Отправляется при создании пациента доктором или мед. персоналом.

Types: user.

``` json
{
    "action": "add"
    ,"patient_name": "Vivian D. Volz"
    ,"patient_id": 6
    ,"executor": "Christopher S. Dewar"
}
```

Отправляется мед. персоналу при удалении доктором пациента.

Types: staff.

``` json
{
    "action": "delete"
    ,"patient_name": "Vivian D. Volz"
    ,"patient_id": 6
}
```

Отправляется мед. персоналу при добавоении доктором разрешений на пациента.

Types: staff.

``` json
{
    "action": "add"
    ,"patient_name": "Vivian D. Volz"
    ,"patient_id": 6
}
```

[Menu](#kolibri-restful-api-manual)
