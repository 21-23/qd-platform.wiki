# QDP (QuickDraw Protocol)

version 0.0.1

## Glossary

**Role** - `player` | `game-master`

**Participant** - Player or Game Master, has `participantId` and `role`

**Puzzle** - a task with `input` and `expected` + options (time limit, sandbox + sandbox options)

**input** - the given data (piece of code)

**expected** - the goal that should be derived from `input`

**Solution** - `Participant`'s input for the given `Puzzle` (could be correct=true|false) + `time`

**Score** - aggregation of `Solution`-s

**Round** - `Puzzle` + `Participant`-s + `Solution`-s + `Score` (round score) (could be current)

**Round phase** - current phase of `Round` (`idle` | `countdown` | `in-progress` | `end`)

**Session** - a set of `Puzzle`-s + `Participant`'s roles + `Score` (aggregate score)

## Service Identities

* "state-service" (Redemption)
* "messenger" (Arnaux)
* "front-service" 
* "sandbox-service" (Zandbak)

*->*  - internal message (e.g. from the UI to front-end-service)

*-->* - [arnaux](https://github.com/games4nerds/arnaux) based message

### ✅ [Arnaux](https://github.com/games4nerds/arnaux) cheсk-in ([helper](https://github.com/games4nerds/message-factory/blob/master/app/arnaux-messages.js#L6)):
```js
{
    to: 'messenger',
    message: {
        name: 'checkin',
        identity: 'zandbak-service'
    }
}
```

### ❓ Game master connects to their session:
1. Game master [_qd-ui](https://github.com/games4nerds/_qd-ui) creates a socket connection to [fe-service](https://github.com/games4nerds/front-end-service)

2. [fe-service](https://github.com/games4nerds/front-end-service) --> [redemption](https://github.com/games4nerds/redemption):

    ```js
    {
        to: 'state-service',
        message: {
            name: 'session.create',
            sessionId: 'rsconf-2017'
        }
    }
    ```

3. [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'front-service',
        message: {
            name: 'session.created',
            sessionId: 'rsconf-2017',
            state: ???
        }
    }
    ```

3. [fe-service](https://github.com/games4nerds/front-end-service) -> [_qd-ui](https://github.com/games4nerds/_qd-ui):
    Game Master

    ```js
    {
        to: '_qd-ui',
        message: {
            name: '???',
            state: ???
        }
    }
    ```

