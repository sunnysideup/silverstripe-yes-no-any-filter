# Silverstripe yes-no-any-filter module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-yes-no-any-filter.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-yes-no-any-filter)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-yes-no-any-filter/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-yes-no-any-filter/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-yes-no-any-filter/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-yes-no-any-filter?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/yes-no-any-filter/version)](https://packagist.org/packages/sunnysideup/yes-no-any-filter)
[![License](https://poser.pugx.org/sunnysideup/yes-no-any-filter/license)](https://packagist.org/packages/sunnysideup/yes-no-any-filter)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/yes-no-any-filter/d/monthly)](https://packagist.org/packages/sunnysideup/yes-no-any-filter)


## TL;DR

### To fix ModelAdmin search:

This is out of the box


### Make summary field colourfull, use this:


```php
private static $summary_fields = [
    'IsReady.NiceAndColourfull' => 'Is Ready',
    'IsClosed.NiceAndColourfullInvertedColours' => 'Closed',
];

```


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/yes-no-any-filter
```

### Configuration



In the `_config` folder you will find the `yes-no-any-filter.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `yes-no-any-filter.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
