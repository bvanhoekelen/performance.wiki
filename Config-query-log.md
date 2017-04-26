# Tables of contents
- [Purpose](#purpose)
- [Code](#code)
- [Exemple](#exemple)
    - [Normal state](#normal-state)
    - [With config item](#with-config-item)
    - [Code fragment](#code-fragment)

## Purpose
You can track query and query time by using the Laravel query log inside the performance tool.

## Code
```php
// Add namespace at the top 
use Performance\Config;

// Set config
Config::setQueryLog(true);
```
```php
Config::setQueryLog( <$status>, <optional:$viewType> );
```
Item | Type | Accept | Default | Optional
--- | --- | --- | --- | ---
$status | `bool` | `true` or `false `| `false` | no
$viewType | `string` | `resume` or `full` | `resume` | yes
***

## Exemple
Note: pay attention on the point label name.
### Normal state
<p align="center"><img src="/bvanhoekelen/performance/raw/master/assets/raw/config-query-resume.png" alt="PHP performance tool - Config::setQueryLog(true)" /></p>

### With config item
<p align="center"><img src="/bvanhoekelen/performance/raw/master/assets/raw/config-query-full.png" alt="PHP performance tool - Config::setQueryLog(true, 'full')" /></p>

## Code fragment
```php
use Performance\Performance;
use Performance\Config;

// Bootstrap class
$foo = new Foo();

class Foo
{
    public function __construct()
    {
        // Enable query log
        Config::setQueryLog(true);
        // OR
//        Config::setQueryLog(true, 'full');

        $this->taskA();

        // Finish all tasks and show test results
        Performance::results();
    }

    public function taskA()
    {
        // Set point Task A
        Performance::point(__FUNCTION__);

        // Create user
        $user = new User();
        $user->name = 'User';
        $user->save();

        // Get users
        $users = User::all();

        // Update user
        $user = User::where('name', 'User')->first();
        $user->email = 'user@user.user';
        $user->save();

        // Delete all
        $users = DB::table('user')->select('*')
            ->where('name', 'User')
            ->delete();

        // Finish point Task A
        Performance::finish();
    }
}
```