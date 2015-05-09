## Customizing your configuration

Default configuration file is located at [lib/carte/shared/default.json](https://github.com/tily/carte/blob/master/lib/carte/shared/default.json).
You can customize your configuration with `config.json` file.

**Server Side:**

```
require 'carte/server'
class Carte::Server
end
```

**Client Side:**

```
gulp = require('gulp')
carteTasks = require('carte/client').tasks
carteTasks.install(gulp, config)
```

## Configuration items