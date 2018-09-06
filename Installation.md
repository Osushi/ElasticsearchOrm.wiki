## Installation

### Laravel Installation

##### 1) Install package using composer.

```bash
$ composer require osushi/elasticsearch-orm:~{version}
```

### Version Metrics

||Elasticsearch 5.6.x|Elasticsearch 6.2.x|
|:---:|:---:|:---:|
|Laravel 5.5.x|~5.6.0|~6.2.0|
|Laravel 5.6.x|~5.6.0|~6.2.0|
|Laravel 5.7.x|~5.6.0|~6.2.0|

e.g.
```bash
$ composer require osushi/elasticsearch-orm:~6.2.0
```

##### 2) Add package service provider.

```php
[config/app.php]
Osushi\ElasticsearchOrm\Providers\ElasticsearchOrmServiceProvider::class
```
	
##### 3) Publishing.

```bash
$ php artisan vendor:publish --provider="Osushi\ElasticsearchOrm\Providers\ElasticsearchOrmServiceProvider"
``` 

