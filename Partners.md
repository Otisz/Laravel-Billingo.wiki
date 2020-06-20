## Index:

- [Official documentation](https://app.swaggerhub.com/apis/Billingo/Billingo/3.0.4#/Partner/ListPartner)
- [Usage](partner-index)

```php
\Billingo::partners()->index(array $payload)
```

## Store:

- [Official documentation](https://app.swaggerhub.com/apis/Billingo/Billingo/3.0.4#/Partner/CreatePartner)
- [Usage](partner-store)

```php
\Billingo::clients()->store(array $clientPayload)
```

## Find a client:
[Check out the official documentation](https://billingo.readthedocs.io/en/latest/clients/#list-of-clients)
```php
\Billingo::clients()->find(int $clientId)
```

## Update a client:
[Check out the official documentation](https://billingo.readthedocs.io/en/latest/clients/#update-a-client)
```php
\Billingo::clients()->update(int $clientId, array $clientPayload)
```

## Delete a client:
[Check out the official documentation](https://billingo.readthedocs.io/en/latest/clients/#delete-client)
```php
\Billingo::clients()->destroy(int $clientId)
```