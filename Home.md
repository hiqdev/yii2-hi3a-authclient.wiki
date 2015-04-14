OAuth2 client for yii2 to login through Hi3a
--------------------------------------------

- It is the part of [Hi3a](https://hiqdev.com/hi3a) and [HiPanel](https://hipanel.com).
- It is based on [yiisoft/yii2-authclient](https://github.com/yiisoft/yii2-authclient).
- Hi3a is AAA server providing OAuth2, ABAC and logging.

### Installation #####################################################################

As usual, [through composer](https://getcomposer.org/).

### Quick Start ######################################################################

To use this extension, add the following code in your application configuration:

```php
    'authClientCollection' => [
        'class' => 'hiqdev\hi3aclient\Collection',
        'clients' => [
            'hi3a' => [
                'class'         => 'common\components\Oauth2Client',
                'site'          => 'sol-hi3a-master.ahnames.com',
                'clientId'      => 'sol-hipanel-master',
                'clientSecret'  => '*******',
            ],
        ],
    ],
```

### Usage #########################################################################

Usage is just the same as yii2-authclient.
See [yii2-authclient](https://github.com/yiisoft/yii2-authclient)
