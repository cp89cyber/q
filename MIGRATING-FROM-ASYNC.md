# Migrating from async to Q

This guide is for teams moving from the [`async` package](https://caolan.github.io/async/v3/docs.html)
to Q. It covers the core `async` helper families that usually come up first in
real migrations, not every helper in the library.

## Who this is for

- `async` is a control-flow library centered on task callbacks and orchestration helpers.
- Q is a promise library centered on composition, chaining, and Node callback adaptation.
- New projects should usually prefer native `Promise` and `async`-`await`, but this guide is for codebases standardizing on Q.

## Mental model shift: task callbacks -> returned promises

With `async`, the unit of work usually looks like a function that accepts a
callback and signals completion by calling `callback(error, result)`.

With Q, the unit of work should return a promise instead. You then compose
those returned promises with:

- `Q.all(...)` for parallel work
- `.then(...)` for ordered steps
- `reduce(..., Q(initial))` for dynamic sequential flows
- `Q.denodeify(...)`, `Q.nfcall(...)`, or `Q.ninvoke(...)` when the underlying
  API still speaks Node callbacks

Error handling moves from checking `error` in callbacks to allowing rejections
to propagate through the promise chain.

## Quick mapping table

| `async` helper | Q approach | Status | Notes |
| --- | --- | --- | --- |
| `async.parallel` | `Q.all(...)` | Direct replacement | Run promise-returning tasks together and get an array of results in input order. |
| `async.series` | chained `.then(...)` or `reduce(..., Q(initial))` | Partial replacement | Q does not have a dedicated `series` helper; sequence tasks manually. |
| `async.waterfall` | chained `.then(...)`; pack multiple outputs into an array or object and unpack with `Q.spread(...)` when needed | Partial replacement | Promise chains model value flow well, but you write the pipeline explicitly. |
| `async.each` / `map` / `filter` | native array iteration plus `Q.all(...)` | Partial replacement | Use native collection methods and promise composition instead of dedicated helpers. |
| Node callback wrappers | `Q.nfcall`, `Q.nfapply`, `Q.ninvoke`, `Q.denodeify`, `deferred.makeNodeResolver` | Direct replacement | Q has first-class adapters for Node-style callbacks. |
| `async.retry` | small custom helper with `Q.delay(...)` | Partial replacement | There is no built-in retry helper, but the behavior is easy to compose. |
| `async.queue` / `priorityQueue` / `cargo` | No direct equivalent | No direct equivalent | Q is not a task queue library. |
| `async.auto` | No direct equivalent | No direct equivalent | Q does not provide dependency-graph orchestration. |
| `parallelLimit` / `seriesLimit` / `mapLimit` / `eachLimit` | No built-in concurrency limiter | No direct equivalent | Q does not ship with concurrency-limited collection helpers. |

## Migration recipes

### `parallel`

Before (`async`):

```javascript
var async = require("async");
var FS = require("fs");

async.parallel([
    function (callback) {
        FS.readFile("users.json", "utf-8", callback);
    },
    function (callback) {
        FS.readFile("roles.json", "utf-8", callback);
    }
], function (error, results) {
    if (error) {
        throw error;
    }

    var users = JSON.parse(results[0]);
    var roles = JSON.parse(results[1]);
    console.log(users.length, roles.length);
});
```

After (Q):

```javascript
var Q = require("q");
var FS = require("fs");

Q.all([
    Q.nfcall(FS.readFile, "users.json", "utf-8"),
    Q.nfcall(FS.readFile, "roles.json", "utf-8")
])
.spread(function (usersText, rolesText) {
    var users = JSON.parse(usersText);
    var roles = JSON.parse(rolesText);
    console.log(users.length, roles.length);
})
.done();
```

### `series`

Before (`async`):

```javascript
var async = require("async");

async.series([
    function (callback) {
        getConfig(callback);
    },
    function (callback) {
        warmCache(callback);
    },
    function (callback) {
        getCurrentUser(callback);
    }
], function (error, results) {
    if (error) {
        throw error;
    }

    console.log(results);
});
```

After (Q):

```javascript
var Q = require("q");

var steps = [
    Q.denodeify(getConfig),
    Q.denodeify(warmCache),
    Q.denodeify(getCurrentUser)
];

steps.reduce(function (soFar, step) {
    return soFar.then(function (results) {
        return Q.fcall(step).then(function (result) {
            results.push(result);
            return results;
        });
    });
}, Q([]))
.then(function (results) {
    console.log(results);
})
.done();
```

If your `series` flow is really a value pipeline, plain chained `.then(...)`
calls are usually clearer than accumulating an array.

### `waterfall`

Before (`async`):

```javascript
var async = require("async");
var FS = require("fs");

async.waterfall([
    function (callback) {
        getUserPath(callback);
    },
    function (path, callback) {
        callback(null, path, "utf-8");
    },
    function (path, encoding, callback) {
        FS.readFile(path, encoding, callback);
    },
    function (text, callback) {
        callback(null, JSON.parse(text));
    }
], function (error, users) {
    if (error) {
        throw error;
    }

    console.log(users.length);
});
```

After (Q):

```javascript
var Q = require("q");
var FS = require("fs");

Q.denodeify(getUserPath)()
.then(function (path) {
    return [path, "utf-8"];
})
.spread(function (path, encoding) {
    return Q.nfcall(FS.readFile, path, encoding);
})
.then(function (text) {
    return JSON.parse(text);
})
.then(function (users) {
    console.log(users.length);
})
.done();
```

`waterfall` maps naturally to `.then(...)`. When one step needs to pass
multiple values to the next step, pack them into an array or object and unpack
them with `Q.spread(...)` or normal property access.

### Callback-based Node APIs

Before (`async`):

```javascript
var FS = require("fs");

function readConfig(callback) {
    FS.readFile("config.json", "utf-8", function (error, text) {
        if (error) {
            return callback(error);
        }

        callback(null, JSON.parse(text));
    });
}
```

After (Q):

```javascript
var Q = require("q");
var FS = require("fs");

var readFile = Q.denodeify(FS.readFile);

function readConfig() {
    return readFile("config.json", "utf-8")
    .then(function (text) {
        return JSON.parse(text);
    });
}
```

For one-off calls, `Q.nfcall(...)` is often shorter:

```javascript
return Q.nfcall(FS.readFile, "config.json", "utf-8")
.then(function (text) {
    return JSON.parse(text);
});
```

For methods, use `Q.ninvoke(...)` so you do not lose the receiver:

```javascript
return Q.ninvoke(redisClient, "get", "user:1:id");
```

If you need lower-level bridging code, Q still supports raw deferreds:

```javascript
var deferred = Q.defer();
legacyOperation(deferred.makeNodeResolver());
return deferred.promise;
```

### Collection helpers: `map` and `each`

Before (`async.map`):

```javascript
var async = require("async");
var FS = require("fs");

async.map(["a.txt", "b.txt"], function (file, callback) {
    FS.readFile(file, "utf-8", callback);
}, function (error, texts) {
    if (error) {
        throw error;
    }

    console.log(texts);
});
```

After (Q):

```javascript
var Q = require("q");
var FS = require("fs");

var readFile = Q.denodeify(FS.readFile);

Q.all(["a.txt", "b.txt"].map(function (file) {
    return readFile(file, "utf-8");
}))
.then(function (texts) {
    console.log(texts);
})
.done();
```

Before (`async.each`):

```javascript
var async = require("async");

async.each(users, function (user, callback) {
    saveUser(user, callback);
}, function (error) {
    if (error) {
        throw error;
    }

    console.log("saved");
});
```

After (Q):

```javascript
var Q = require("q");

var saveUserAsync = Q.denodeify(saveUser);

Q.all(users.map(function (user) {
    return saveUserAsync(user);
}))
.then(function () {
    console.log("saved");
})
.done();
```

For `filter`, map each input to a promised predicate result, wait with
`Q.all(...)`, then keep the original values whose predicate resolved to `true`.

### `retry`

Before (`async`):

```javascript
var async = require("async");

async.retry({times: 3, interval: 100}, function (callback) {
    fetchRemoteState(callback);
}, function (error, result) {
    if (error) {
        throw error;
    }

    console.log(result);
});
```

After (Q):

```javascript
var Q = require("q");

function retry(operation, attempts, delayMs) {
    return Q.fcall(operation).fail(function (error) {
        if (attempts <= 1) {
            throw error;
        }

        return Q.delay(delayMs).then(function () {
            return retry(operation, attempts - 1, delayMs);
        });
    });
}

retry(Q.denodeify(fetchRemoteState), 3, 100)
.then(function (result) {
    console.log(result);
})
.done();
```

Q does not provide a built-in retry helper. Keep retry logic small and local so
the control flow stays obvious.

## Gaps: where Q is not a drop-in replacement

Q is good at promise composition. It is not a full replacement for every
orchestration helper in `async`.

- Queueing is not a first-class Q feature. `async.queue`,
  `async.priorityQueue`, and `async.cargo` do not have direct equivalents.
- Dependency-graph orchestration is not a first-class Q feature.
  `async.auto` does not have a direct equivalent.
- Concurrency-limited orchestration is not a first-class Q feature. Helpers
  like `parallelLimit`, `seriesLimit`, `mapLimit`, and `eachLimit` do not have
  built-in Q replacements.

If those helpers are central to your codebase, keep `async` for that part of
the system or extract small custom helpers. Do not pretend Q has a drop-in
replacement when it does not.

`Q.delay(...)` and `Q.timeout(...)` are useful timing helpers, but they are not
queueing, dependency-management, or concurrency-control primitives.

## Migration checklist

- Convert each callback-taking task into a promise-returning function.
- Replace `async.parallel` with `Q.all(...)` where tasks can run together.
- Replace `async.series` and `async.waterfall` with `.then(...)` chains or
  `reduce(..., Q(initial))`, depending on whether the flow is static or dynamic.
- Wrap Node callback APIs with `Q.denodeify(...)`, `Q.nfcall(...)`,
  `Q.nfapply(...)`, or `Q.ninvoke(...)`.
- Use `Q.spread(...)` when a step needs to unpack multiple values from a prior
  array result.
- Keep `async` or custom helpers for queues, dependency graphs, and
  concurrency-limited orchestration.
- Use `Q.delay(...)` and `Q.timeout(...)` for timing concerns only, not as
  substitutes for orchestration primitives.
