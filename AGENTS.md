# MageSuite_RestApiRateLimitTerminator

## Overview

- Module: `MageSuite_RestApiRateLimitTerminator`
- Namespace: `MageSuite\RestApiRateLimitTerminator`
- Package: `creativestyle/magesuite-rest-api-rate-limit-terminator`
- GitLab repo: `magesuite/rest-api-rate-limit-terminator`
- Project: reusable MageSuite module (blocking and cart limits added for Pack2Go, P2G)
- Depends on:
  - `Magento_Config`: the only declared sequence entry
  - `Magento_Quote` (not declared): `quote.fingerprint` column, plugins on `Magento\Quote\Api\CartRepositoryInterface`
  - `Magento_Checkout` (not declared): plugins on `Magento\Checkout\Model\Session` and `Magento\Checkout\Model\Cart\CartInterface`
  - `Magento_Webapi` (not declared): REST and SOAP request plugins
  - `Magento_Customer` (not declared): customer session in the cart limit
- Admin config: MageSuite tab, section `rest_api_rate_limit_terminator`
- ACL: `MageSuite_RestApiRateLimitTerminator::configuration`
- Config reader: `Helper/Configuration.php`

## Summary

Lifts Magento's Web API input limits (REST array items, REST and GraphQL search criteria page size) to 999999 so integrations can send and fetch large payloads. It also hardens the shop against fake guest-cart and customer creation through the API: configurable REST and SOAP services (by default `POST /rest/V1/guest-carts`, `POST /rest/V1/customers` and their SOAP equivalents) are blocked unless the caller is authorised for a given ACL resource. Optionally, a new guest quote is refused when an active guest quote with the same request fingerprint (user agent, IP, referer) was created within a TTL. A per-cart line limit for guests and logged-in customers caps storefront add-to-cart.

## Features

### 1. Web API limits override

- Why: Magento's default `complexArrayItemLimit` and `maximumPageSize` break integrations sending or reading many items
- Entry: `etc/di.xml` (global), constructor arguments set to `999999` for `Magento\Framework\Webapi\Validator\EntityArrayValidator::complexArrayItemLimit`, `Magento\Framework\Webapi\Validator\SearchCriteriaValidator::maximumPageSize`, `Magento\Framework\GraphQl\Query\Resolver\Argument\Validator\SearchCriteriaValidator::maxPageSize`
- Gotchas:
  - this is the module's original purpose (package description "Override for Magento Rest API items limit"); the name refers to these limits, not to HTTP rate limiting

### 2. Blocked REST/SOAP services (P2G-2461)

- Why: an unused `/rest/V1/guest-carts` endpoint was abused to flood the database with fake carts; anonymous customer creation through the API was closed at the same time
- Entry: `Plugin/Framework/Webapi/Rest/RequestMethodValidator/ValidateRequest.php`, before `Magento\Framework\Webapi\Rest\RequestValidatorInterface::validate`, `etc/webapi_rest/di.xml`, sortOrder 10; `Plugin/Webapi/Controller/Soap/ValidateRequest.php`, before `Magento\Webapi\Controller\Soap::dispatch`, `etc/webapi_soap/di.xml`, sortOrder 10; matching in `Service/ValidateService.php`
- Config: `rest_api_rate_limit_terminator/blocked_services/rest` (rows `service_url`, `http_method`, `service_acl`), `.../soap` (rows `service_url` = SOAP service name, `service_acl`); defaults in `etc/config.xml` block guest-cart and customer creation with ACL `Magento_Checkout::checkout` / `Magento_Customer::create`
- Logic:
  - REST: the request URI (trailing `/` removed) must equal `service_url` exactly; an empty `http_method` matches any method
  - SOAP: the `services` request parameter must equal `service_url` exactly
  - a matching request passes only when `\Magento\Framework\AuthorizationInterface::isAllowed(service_acl)` is true (admin or integration token with that resource); otherwise `LocalizedException` "This service is blocked."
- Gotchas:
  - REST matching uses `getRequestUri()`, which still holds the store code and query string: `/rest/default/V1/guest-carts`, `/rest/all/V1/...` or `/rest/V1/guest-carts?x=1` do not match `/rest/V1/guest-carts` and are not blocked
  - in the REST plugin `$blockedServiceData['service_url'] = rtrim(...)` is assigned and never used, so a configured URL with a trailing `/` never matches
  - SOAP: a request with several services (`services=a,b`) does not match a single configured name
  - a headless storefront that creates guest carts through REST stops working with the defaults
  - the HTTP method option `OPTION` in `Block/Adminhtml/Form/Field/HttpMethodColumn.php` is not a real method (`OPTIONS`)

### 3. Guest quote fingerprint (P2G-2461)

- Why: stop scripts from creating many guest quotes in a row
- Entry: `Model/Quote/Model/QuoteRepository/SetFingerprint.php` (before `save`, sortOrder 10) and `ValidateFingerprint.php` (around `save`, sortOrder 20) on `Magento\Quote\Api\CartRepositoryInterface`; `Plugin/Checkout/Model/Session/ValidateFingerprint.php`, after `Magento\Checkout\Model\Session::getQuote`; all in global `etc/di.xml`; logic in `Service/FingerprintManager.php`
- Config: `rest_api_rate_limit_terminator/checkout/enable_fingerprint_for_guests` default `0`; `fingerprint_ttl` default `1` (minutes)
- DB: `quote.fingerprint` varchar(40)
- Logic:
  - fingerprint = sha1 of serialized user agent, remote IP and HTTP referer; set on every save of a guest quote
  - a new guest quote (no ID) is refused when an active quote with the same fingerprint was created within the TTL: `LocalizedException` "Fingerprint mismatch. Please refresh the cart."
  - the session plugin does the same check when a guest quote without a fingerprint is first returned by `getQuote()`
- Gotchas:
  - the `SetFingerprint` sort order must stay lower than `ValidateFingerprint`, otherwise the new quote has no fingerprint when validated
  - the session plugin throws from `getQuote()`, so with the option on, guests sharing IP, user agent and referer (office NAT) within the TTL can get errors on any page that reads the quote
  - no `db_schema_whitelist.json` for the `quote.fingerprint` column

### 4. Cart line limit (P2G-2461)

- Entry: `Plugin/Checkout/Model/Cart/LimitCartItems.php`, before `Magento\Checkout\Model\Cart\CartInterface::addProduct`, `etc/frontend/di.xml`, no sortOrder; customer session injected as `Proxy` (MGS-5791)
- Config: `rest_api_rate_limit_terminator/checkout/guests_cart_items_limit` default `50`, `authorized_cart_items_limit` default `50`
- Logic:
  - counts top-level quote items (lines, not quantity); adding when the count reaches the limit throws "You cannot add more than %1 items to the cart."
- Gotchas:
  - storefront only (frontend area, `Magento\Checkout\Model\Cart`); items added through REST or GraphQL are not limited

## Known inaccuracies

- `etc/module.xml` sequences only `Magento_Config`; `Magento_Quote`, `Magento_Checkout`, `Magento_Webapi` and `Magento_Customer` are used but not declared, and `composer.json` requires only `magento/framework`
- ACL resource sits directly under `Magento_Backend::admin` instead of `Magento_Config::config`

## Tests

- `Test/Integration/Plugin/Checkout/Model/Cart/LimitCartItemsTest.php`: limit for guest and logged-in customer
- `Test/Integration/Model/Quote/Model/QuoteRepository/ValidateFingerprintTest.php`: second guest quote refused with the option on, allowed with it off
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-rest-api-rate-limit-terminator/Test/` (run as in `mgs-cli`)
- Not covered: REST/SOAP service blocking, the session plugin, the Web API limit overrides
