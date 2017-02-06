# QDP (QuickDraw Protocol)

version 0.0.1

## Service Identities

* "state-service" (Redemption)
* "messenger" (Arnaux)
* "front-service" 
* "sandbox-service" (Zandbak)

*->*  - internal message (e.g. from the UI to front-end-service)

*-->* - [arnaux](https://github.com/games4nerds/arnaux) based message

### ✅ [Arnaux](https://github.com/games4nerds/arnaux) chekin ([helper](https://github.com/games4nerds/message-factory/blob/master/app/arnaux-messages.js#L6)):

        {
            to: 'messenger',
            message: {
                name: 'checkin',
                identity: 'zandbak-service'
            }
        }

### ❓ Solution flow (user (*abcd-1234-qwer-5678*) adds a new character in input *map()*:
??? Add puzzle index + game id ???

1. [_qf-ui](https://github.com/games4nerds/_qd-ui) -> [fe-service](https://github.com/games4nerds/front-end-service):

        {
            to: 'front-end-service',
            message: {
                type: 'solution',
                input: 'map()'
            }
        }

2. [fe-service](https://github.com/games4nerds/front-end-service) --> [redemption](https://github.com/games4nerds/redemption):

        {
            to: 'StateService',
            message: {
                type: 'solution',
                input: 'map()',
                userId: 'abcd-1234-qwer-5678',
                timestamp: 1486383595315
            }
        }

3. [redemption](https://github.com/games4nerds/redemption) --> [zandbak-service](https://github.com/games4nerds/zandbak-service):

        {
            to: 'zandbak-service',
            message: {
                type: 'solution',
                input: 'map()',
                taskId: 'task-0'
            }
        }

4. [zandbak-service](https://github.com/games4nerds/zandbak-service) --> [redemption](https://github.com/games4nerds/redemption):

        {
            to: 'StateService',
            message: {
                type: 'solved',
                task: {
                    type: 'solution',
                    input: 'map()',
                    taskId: 'task-0'
                },
                error: null, // TODO: string? JS object?
                result: [14, 18] // TODO: string? JS object?
            }
        }

5. [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service):

        {
            to: 'front-end-service',
            message: {
                type: 'solved',
                input: 'map()',
                userId: 'abcd-1234-qwer-5678',
                timestamp: 1486383595315,
                error: null,
                result: [14, 18],
                correct: false
            }
        }

6. redemption -> game-master???

7. [fe-service](https://github.com/games4nerds/front-end-service) -> [_qf-ui](https://github.com/games4nerds/_qd-ui):

        {
            to: '_qd-ui',
            message: {
                type: 'solved',
                input: 'map()',
                timestamp: 1486383595315,
                error: null,
                result: [14, 18],
                correct: false
            }
        }

### ❓ User connection flow (user (*abcd-1234-qwer-5678*) opens the *game.html* page with game-id *rsconf-2017*:
1. [_qf-ui](https://github.com/games4nerds/_qd-ui) create a new ws connection to [fe-service](https://github.com/games4nerds/front-end-service). 

2. [fe-service](https://github.com/games4nerds/front-end-service) --> [redemption](https://github.com/games4nerds/redemption):

        {
            to: 'StateService',
            message: {
                type: 'user-connected',
                gameId: 'rsconf-2017',
                userId: 'abcd-1234-qwer-5678',
            }
        }

3. [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service):

        {
            to: 'front-end-service',
            message: {
                type: 'game-state',
                gameId: 'rsconf-2017',
                userId: 'abcd-1234-qwer-5678',
                ???
            }
        }

4. redemption -> game-master???

### ❓ User dis-connection flow (user (*abcd-1234-qwer-5678*) closes the *game.html* page with game-id *rsconf-2017*:

1. [_qf-ui](https://github.com/games4nerds/_qd-ui) drops a ws connection to [fe-service](https://github.com/games4nerds/front-end-service).

2. [fe-service](https://github.com/games4nerds/front-end-service) --> [redemption](https://github.com/games4nerds/redemption):

        {
            to: 'StateService',
            message: {
                type: 'user-disconnected',
                gameId: 'rsconf-2017',
                userId: 'abcd-1234-qwer-5678',
            }
        }

### ❓ Game master selects a puzzle (click on puzzle number 4):

1. [_qf-ui](https://github.com/games4nerds/_qd-ui) -> [fe-service](https://github.com/games4nerds/front-end-service):

        {
            to: 'front-end-service',
            message: {
                type: 'new-puzzle',
                index: 3,
                phase: 'idle',
                gameId: 'rsconf-2017',
            }
        }

2. [fe-service](https://github.com/games4nerds/front-end-service) --> [redemption](https://github.com/games4nerds/redemption):

        {
            to: 'StateService',
            message: {
                type: 'new-puzzle',
                gameId: 'rsconf-2017',
                index: 3,
                phase: 'idle',
            }
        }

3. [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service):

        {
            to: 'front-end-service',
            message: {
                type: 'new-puzzle',
                gameId: 'rsconf-2017',
                index: 3,
                phase: 'idle'
            }
        }

4. [fe-service](https://github.com/games4nerds/front-end-service) --> [_qf-ui](https://github.com/games4nerds/_qd-ui):

        {
            to: '_qd-ui',
            message: {
                type: 'new-puzzle',
                index: 3,
                phase: 'idle'
            }
        }