## Getting a Match Model

Most of this is covered on the [Eloquent documentation](http://laravel.com/docs/5.1/eloquent#retrieving-single-models) on Laravel's website.

All of the models are namespaced in `Reflex\Database\Models`, such as `Reflex\Database\Models\Match`.

## Relationships

Eloquent includes [Relationships](http://laravel.com/docs/5.1/eloquent-relationships) so you can retrieve attributes of the match. Some of these include;

```php

$match = Match::find(25);

/**
 * Retrieve the matches' server
 */
$server = $match->server;

/**
 * Retrieve the matches' season (if it is attached, otherwise it will return null)
 */
$season = $match->season;

/**
 * Retrieve the team A and B from the match
 */
$teamA = $match->teamA;
$teamB = $match->teamB;

/**
 * Retrieve the current map attached to the match
 */
$map = $match->map;

```

## Getting connect strings

We have provided attributes to get connect strings, as shown below:

```php

echo $match->connect; // Returns 'connect {ip};; password {password}'

echo $match->gotv_connect; // Returns 'connect {gotv_ip}'

```

## Sending commands to the node.js server

We have created several functions in the match model so you can send to the node.js server. They are shown below:

```php

$match = Match::find(25);

/**
 * Starts the match
 */
$match->startMatch();

/**
 * Stops the match
 */
$restart = true; // Restart the match?
$match->stopMatch($restart);

/**
 * Sends a rcon command to the server
 */
$match->executeRcon('say Hello World!');

/**
 * Skips the knife round
 */
$match->skipKnife();

/**
 * Forces the knife round
 */
$match->forceKnife();

/**
 * Ends the knife round
 */
$match->endKnife();

/**
 * Force starts the match
 */
$match->forceStart();

/**
 * Toggles pause
 */
$match->togglePause();

/**
 * Fixes the team names
 */
$match->fixTeamNames();

/**
 * Toggles the streamer ready attribute
 */
$match->toggleStreamerReady();
```

If you want to run custom eBot commands, we have made a class so you can:

```php

use Reflex\Socket\Socket;

$match = Match::find(25);
$eBotIP = '';
$extra = '';

Socket::send('command', $match, $eBotIP, $extra);

```