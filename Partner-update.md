## Schema
[Official Schema](https://app.swaggerhub.com/apis/Billingo/Billingo/3.0.4#/Partner/UpdatePartner)

## Usage

```php
\Billingo::partners()->update(int $partnerID, array $payload)
```


## Example Request
```php
[
  "name" => "Szalai Dorottya"
  "address" => [
    "country_code" => "SM"
    "post_code" => "7574"
    "city" => "Rétság"
    "address" => "Mihály országút 6. 21. emelet"
  ]
  "emails" => [
    "ybiro@example.net"
  ]
  "taxcode" => 816665
  "iban" => "HU83459128585255584332340564"
  "swift" => "GSFZAZD1R0Z"
  "account_number" => "HU23037193646063616319761102"
  "phone" => "06-88-829-8646"
]
```

## Response
```php
[
  "id" => 1729074804
  "name" => "Szalai Dorottya"
  "address" => [
    "country_code" => "SM"
    "post_code" => "7574"
    "city" => "Rétság"
    "address" => "Mihály országút 6. 21. emelet"
  ]
  "emails" => [
    "ybiro@example.net"
  ]
  "taxcode" => "816665"
  "iban" => "HU83459128585255584332340564"
  "swift" => "GSFZAZD1R0Z"
  "account_number" => "HU23037193646063616319761102"
  "phone" => "06-88-829-8646"
]
```