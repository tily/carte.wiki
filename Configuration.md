Default configuration file is located at [lib/carte/shared/default.json](https://github.com/tily/carte/blob/master/lib/carte/shared/default.json).
You can customize your configuration with `config.json` file.

```
require 'carte/server'
class Carte::Server
end
```

```
gulp = require('gulp')
carteTasks = require('carte/client').tasks
carteTasks.install(gulp, config)
```


