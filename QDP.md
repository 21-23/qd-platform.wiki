# QDP (QuickDraw Protocol)

version 0.0.1

## Glossarium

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

### ✅ [Arnaux](https://github.com/games4nerds/arnaux) chekin ([helper](https://github.com/games4nerds/message-factory/blob/master/app/arnaux-messages.js#L6)):
```js
{
    to: 'messenger',
    message: {
        name: 'checkin',
        identity: 'zandbak-service'
    }
}
```
### 〽️ Solution flow (user (*abcd-1234-qwer-5678*) adds a new character in input *map()*:
??? Add puzzle index + game id ???

1. [_qd-ui](https://github.com/games4nerds/_qd-ui) -> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'front-service',
        message: {
            name: 'solution',
            input: 'map()'
        }
    }
    ```

2. [fe-service](https://github.com/games4nerds/front-end-service) --> [redemption](https://github.com/games4nerds/redemption):

    ```js
    {
        to: 'state-service',
        message: {
            name: 'participant.input',
            input: 'map()',
            sessionId: 'rs-conf-2017',
            participantId: 'abcd-1234-qwer-5678',
            timestamp: 1486383595315
        }
    }
    ```
3. [redemption](https://github.com/games4nerds/redemption) --> [zandbak-service](https://github.com/games4nerds/zandbak-service):

    ```js
    {
        to: 'sandbox-service',
        message: {
            name: 'solution.evaluate',
            solution: 'map()',
            taskId: 'task-0'
        }
    }
    ```
4. [zandbak-service](https://github.com/games4nerds/zandbak-service) --> [redemption](https://github.com/games4nerds/redemption):

    ```js
    {
        to: 'state-service',
        message: {
            name: 'solution.evaluated',
            taskId: 'task-0',
            error{null|Object}: "PipeError: EPIPE",
            result{null|Object}: [14, 18]
        }
    }
    ```
5. [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service) (sent to gameMaster too): 

    ```js
    {
        to: 'front-service',            
        message: {
            name: 'solution.evaluated',
            sessionId: 'rs-conf-2017',
            participantId: 'abcd-1234-qwer-5678',
            error{null|Object}: "TypeError: :(",
            result{null|Object}: [14, 18],
            time: 201200, //ms
            length: 37,
            correct: false
        }
    }
    ```
6. [fe-service](https://github.com/games4nerds/front-end-service) -> [_qd-ui](https://github.com/games4nerds/_qd-ui):

    Player:

    ```js
    {
        to: '_qd-ui',            
        message: {
            name: 'solution.evaluated',
            error{null|Objectl}: "TypeError: :(",
            result{null|Object}: [14, 18],
            time: 2, //s
            correct: false
        }
    }
    ```

    GameMaster:
    ```js
    {
        to: 'front-service',            
        message: {
            name: 'solution.evaluated',
            participantId: 'abcd-1234-qwer-5678',
            time: 2, //s
            length: 37,
            correct: false
        }
    }
    ```

### ❓ User connection flow (user (*abcd-1234-qwer-5678*) opens the *game.html* page with game-id *rsconf-2017*:
1. [_qd-ui](https://github.com/games4nerds/_qd-ui) creates a new ws connection to [fe-service](https://github.com/games4nerds/front-end-service).

    1.1. [fe-service](https://github.com/games4nerds/front-end-service) Check if such user is already in lobby. If not - add to lobby. If yes - close the prev connection and go to next step.

2. [fe-service](https://github.com/games4nerds/front-end-service) --> [redemption](https://github.com/games4nerds/redemption):

    ```js
    {
        to: 'state-service',
        message: {
            name: 'user-connected',
            sessionId: 'rsconf-2017',
            participantId: 'abcd-1234-qwer-5678',
        }
    }
    ```

3. [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'front-service',
        message: {
            name: 'user-connected',
            sessionId: 'rsconf-2017',
            participantId: 'abcd-1234-qwer-5678',
            role: 'player', // player | game-master
        }
    }
    ```

    3.1. If the role was detected correctly [fe-service](https://github.com/games4nerds/front-end-service) moves user from lobby to participants hall according to role.

4. [fe-service](https://github.com/games4nerds/front-end-service) --> [_qd-ui](https://github.com/games4nerds/_qd-ui):

    GameMaster

    ```js
    {
        to: 'front-service',
        message: {
            name: 'new-user',
            participantId: 'abcd-1234-qwer-5678',
            displayName: 'John Walker'
        }
    }
    ```

5. [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service):

    Player

    ```js
    {
        to: 'front-service',
        message: {
            name: 'game-state',
            sessionId: 'rsconf-2017',
            participantId: 'abcd-1234-qwer-5678',
            ??? state ???
        }
    }
    ```

### ❓ User dis-connection flow (user (*abcd-1234-qwer-5678*) closes the *game.html* page with game-id *rsconf-2017*:

1. [_qd-ui](https://github.com/games4nerds/_qd-ui) drops a ws connection to [fe-service](https://github.com/games4nerds/front-end-service).

2. [fe-service](https://github.com/games4nerds/front-end-service) --> [redemption](https://github.com/games4nerds/redemption):

    ```js
    {
        to: 'state-service',
        message: {
            name: 'user-disconnected',
            sessionId: 'rsconf-2017',
            userId: 'abcd-1234-qwer-5678',
        }
    }
    ```

### ❓ Game master selects a puzzle (click on puzzle number 4):

1. [_qd-ui](https://github.com/games4nerds/_qd-ui) -> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'front-service',
        message: {
            name: 'select-puzzle',
            index: 3,
        }
    }
    ```

2. [fe-service](https://github.com/games4nerds/front-end-service) --> [redemption](https://github.com/games4nerds/redemption):

    ```js
    {
        to: 'state-service',
        message: {
            name: 'puzzleIndex.set',
            sessionId: 'rsconf-2017',
            puzzleIndex: 3
        }
    }
    ```

3. [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'front-service',
        message: {
            name: 'puzzle.changed',
            sessionId: 'rsconf-2017',
            puzzleIndex: 3,
            puzzleName: 'Map',
            timeLimit: 180
        }
    }
    ```

4. [fe-service](https://github.com/games4nerds/front-end-service) --> [_qd-ui](https://github.com/games4nerds/_qd-ui):

    Player:
    ```js
    {
        to: '_qd-ui',
        message: {
            name: 'puzzle.changed',
            puzzleIndex: 3,
            puzzleName: 'Map',
            timeLimit: 180
        }
    }
    ```

### ❓ Game master starts a round (click on the "Start" button):

1. [_qd-ui](https://github.com/games4nerds/_qd-ui) -> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'front-service',
        message: {
            name: 'start-round'
        }
    }
    ```

2. [fe-service](https://github.com/games4nerds/front-end-service) --> 
[redemption](https://github.com/games4nerds/redemption):

    ```js
    {
        to: 'state-service',
        message: {
            name: 'roundPhase.set',
            roundPhase: "countdown",
            sessionId: 'rsconf-2017'
        }
    }
    ```

3. [redemption](https://github.com/games4nerds/redemption) --> [zandbak-service](https://github.com/games4nerds/zandbak-service):

    ```js
    {
        to: 'sandbox-service',
        message: {
            name: 'sandbox.set',
            input{JSON}: '[]',
            settings: {
                timeout: 50,
                reloadWorkers: false,
                refillWorkers: false
            }
        }
    }
    ```

4. [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'front-service',
        message: {
            name: 'roundPhase.changed',
            roundPhase: "countdown",
            sessionId: 'rsconf-2017'
        }
    }
    ```

5. [fe-service](https://github.com/games4nerds/front-end-service) -> [_qf-ui](https://github.com/games4nerds/_qd-ui):

    ```js
    {
        to: '_qd-ui',
        message: {
            name: 'roundPhase.changed',
            roundPhase: 'countdown'
        }
    }
    ```


6.  [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'front-service',
        message: {
            name: 'startCountdown.changed',
            startCountdown: 3,
            sessionId: 'rsconf-2017'
        }
    }
    ```


7. [fe-service](https://github.com/games4nerds/front-end-service) -> [_qd-ui](https://github.com/games4nerds/_qd-ui):

    ```js
    {
        to: '_qd-ui',
        message: {
            name: 'startCountdown.changed',
            startCountdown: 3                
        }
    }
    ```

    Steps 6. and 7. are repeated until startCountdown is 0 (including).


8. [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'front-service',
        message: {
            name: 'roundPhase.changed',
            roundPhase: "in-progress",
            sessionId: 'rsconf-2017'
        }
    }
    ```

9. [fe-service](https://github.com/games4nerds/front-end-service) -> [_qd-ui](https://github.com/games4nerds/_qd-ui):

    ```js
    {
        to: '_qd-ui',
        message: {
            name: 'roundPhase.changed',
            roundPhase: "in-progress"
        }
    }
    ```


10.  [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'front-service',
        message: {
            name: 'puzzle',
            input: '[]',
            expected: '{}',
            sessionId: 'rsconf-2017'
        }
    }
    ```

11. [fe-service](https://github.com/games4nerds/front-end-service) -> [_qf-ui](https://github.com/games4nerds/_qd-ui):

    ```js
    {
        to: '_qd-ui',
        message: {
            name: 'puzzle',
            input: '[]',
            expected: '{}' 
        }
    }
    ```

12. [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'front-service',
        message: {
            name: 'roundCountdown.changed',
            roundCountdown: 180,
            sessionId: 'rsconf-2017'
        }
    }
    ```

13. [fe-service](https://github.com/games4nerds/front-end-service) -> [_qd-ui](https://github.com/games4nerds/_qd-ui):

    ```js
    {
        to: '_qd-ui',
        message: {
            name: 'roundCountdown.changed',
            roundCountdown: 180
        }
    }
    ```

    Steps 12. and 13. are repeated until roundCountdown reaches 0 OR round is stopped by game master (go to step 4 in the next flow).

### ❓ Game master stops the round (click on the "Stop" button):

1. [_qd-ui](https://github.com/games4nerds/_qd-ui) -> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'front-service',
        message: {
            name: 'end-round'
        }
    }
    ```

2. [fe-service](https://github.com/games4nerds/front-end-service) --> 
[redemption](https://github.com/games4nerds/redemption):

    ```js
    {
        to: 'state-service',
        message: {
            name: 'roundPhase.set',
            roundPhase: "end",
            sessionId: 'rsconf-2017'
        }
    }
    ```

3. [redemption](https://github.com/games4nerds/redemption) --> [zandbak-service](https://github.com/games4nerds/zandbak-service):

    ```js
    {
        to: 'sandbox-service',
        message: {
            name: 'sandbox.reset'
        }
    }
    ```

4. [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'front-service',
        message: {
            name: 'roundPhase.changed',
            roundPhase: "end",
            sessionId: 'rsconf-2017'
        }
    }
    ```

5. [fe-service](https://github.com/games4nerds/front-end-service) -> [_qd-ui](https://github.com/games4nerds/_qd-ui):

    ```js
    {
        to: '_qd-ui',
        message: {
            name: 'roundPhase.changed',
            roundPhase: "end"
        }
   }
    ```

6.  [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'front-service',
        message: {
            name: 'score',
            sessionId: 'rsconf-2017',                
            roundScore: [{
                participantId: 'abcd-1234-qwer-5678',                    
                time: 12, // s
                length: 37,
                correct: false
            }],
            aggregateScore: [{
                participantId: 'abcd-1234-qwer-5678',                    
                time: 12 // s
            }]
        }
    }
    ```

7. [fe-service](https://github.com/games4nerds/front-end-service) -> [_qd-ui](https://github.com/games4nerds/_qd-ui):

    GameMaster

    ```js
    {
        to: '_qd-ui',
        message: {
            name: 'score',
            roundScore: [{
                participantId: 'abcd-1234-qwer-5678',                    
                time: 12, // s
                length: 37,
                correct: false
            }],
            aggregateScore: [{
                participantId: 'abcd-1234-qwer-5678',                    
                time: 12 // s
            }]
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

