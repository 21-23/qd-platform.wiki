### ❓ Participant connection flow (participant (*abcd-1234-qwer-5678*) opens the *game.html* / *game-master.html* page with game-id *rsconf-2017*:
1. [_qd-ui](https://github.com/games4nerds/_qd-ui) creates a new ws connection to [fe-service](https://github.com/games4nerds/front-end-service).

    1.1. [fe-service](https://github.com/games4nerds/front-end-service) Check if such user is already in lobby. If not - add to lobby. If yes - close the prev connection and go to next step.

2. [fe-service](https://github.com/games4nerds/front-end-service) --> [redemption](https://github.com/games4nerds/redemption):

    ```js
    {
        to: 'state-service',
        message: {
            name: 'session.join',
            sessionId: 'rsconf-2017',
            participantId: 'abcd-1234-qwer-5678',
            role: 'game-master'
        }
    }
    ```

3. [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'front-service',
        message: {
            name: 'participant.joined',
            sessionId: 'rsconf-2017',
            participantId: 'abcd-1234-qwer-5678',
            role: 'player', // player | game-master
        }
    }
    ```

    3.1. If the role was detected correctly [fe-service](https://github.com/games4nerds/front-end-service) moves user from lobby to participants hall according to role. If the lobby user is disconnected - [fe-service](https://github.com/games4nerds/front-end-service) sends to [redemption](https://github.com/games4nerds/redemption) `session.leave`. Nothing to [_qd-ui](https://github.com/games4nerds/_qd-ui).
    
    3.2 If the requested role is different from the participant's role in state-service - state service rejects the participant, fe-service rejects the connection (see Participant disconnection flow):

    [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'front-service',
        message: {
            name: 'participant.kick',
            sessionId: 'rsconf-2017',
            participantId: 'abcd-1234-qwer-5678'
        }
    }
    ```

4. [fe-service](https://github.com/games4nerds/front-end-service) --> [_qd-ui](https://github.com/games4nerds/_qd-ui):

    GameMaster

    ```js
    {
        to: '_qd-ui',
        message: {
            name: 'participant.joined',
            participantId: 'abcd-1234-qwer-5678',
            displayName: 'John Walker'
        }
    }
    ```

5. [IF player] [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'front-service',
        message: {
            name: 'player.sessionState',
            sessionId: 'rsconf-2017',
            participantId: 'abcd-1234-qwer-5678',
            puzzleIndex: 4,
            puzzleCount: 10,
            puzzle: {
                name: 'Puzzle name',
                input: '[{ ... }]',
                expected: '[1, 2, 3]',
                timeLimit: 240 // s
            },
            roundPhase: 'in-progress',
            roundCountdown: 55, // s
            startCountdown: 0, // s
            playerInput: 'map(() => {})',
            solution{null|Object}: {
                error{null|String}: 'whoa, whoa',
                result{null|String}: null,
                correct{correct|partial|incorrect|undefined}: 'incorrect'
                time: 2123 // ms
            }
        }
    }
    ```

6. [IF game.html] [fe-service](https://github.com/games4nerds/front-end-service) --> [_qd-ui](https://github.com/games4nerds/_qd-ui):

    ```js
    {
        to: '_qd-ui',
        message: {
            name: 'player.sessionState',
            displayName: 'Bat Man',
            puzzleIndex: 4,
            puzzleCount: 10,
            puzzle: {
                name: 'Puzzle name',
                input: '[{ ... }]',
                expected: '[1, 2, 3]',
                timeLimit: 240 // s
            },
            roundPhase: 'in-progress',
            roundCountdown: 55, // s
            startCountdown: 0, // s
            playerInput: 'map(() => {})',
            solution{null|Object}: {
                error{null|String}: 'whoa, whoa',
                result{null|String}: null,
                correct{correct|partial|incorrect|undefined}: 'incorrect'
                time: 2123 // ms
            }
        }
    }
    ```

    After session state restore UI (game.html) MUST send the restored `playerInput` as a solution for validation. It will force solution flow => current round stats update

7. [IF game master] [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'front-service',
        message: {
            name: 'gameMaster.sessionState',
            sessionId: 'rsconf-2017',
            participantId: 'abcd-1234-qwer-5678',
            puzzleIndex: 4,
            puzzleCount: 10,
            puzzle: {
                name: 'Puzzle name',
                input: '[{ ... }]',
                expected: '[1, 2, 3]',
                timeLimit: 240 // s
            },
            roundPhase: 'in-progress',
            roundCountdown: 55, // s
            startCountdown: 0, // s
            players: [{
                participantId: 'abcd-1234-qwer-5678',
                inputLength: 37,
                solution: null | { time{seconds}, code, correct },
                aggregateScore: null | time{seconds}
            }]
        }
    }
    ```

8. [IF game-master.html] [fe-service](https://github.com/games4nerds/front-end-service) --> [_qd-ui](https://github.com/games4nerds/_qd-ui):


    ```js
    {
        to: '_qd-ui',
        message: {
            name: 'gameMaster.sessionState',
            displayName: 'Bat Man',
            puzzleIndex: 4,
            puzzleCount: 10,
            puzzle: {
                name: 'Puzzle name',
                input: '[{ ... }]',
                expected: '[1, 2, 3]',
                timeLimit: 240 // s
            },
            roundPhase: 'in-progress',
            roundCountdown: 55, // s
            startCountdown: 0, // s
            players: [{
                participantId: 'abcd-1234-qwer-5678',
                displayName: 'John Walker',
                inputLength: 37,
                solution: null | { time{seconds}, code, correct },
                aggregateScore: null | time{seconds}
            }]            
        }
    }
    ```


### ❓ Participant disconnection flow (participant (*abcd-1234-qwer-5678*) closes the *game.html* page with game-id *rsconf-2017*:

1. [_qd-ui](https://github.com/games4nerds/_qd-ui) drops a ws connection to [fe-service](https://github.com/games4nerds/front-end-service).

2. [fe-service](https://github.com/games4nerds/front-end-service) --> [redemption](https://github.com/games4nerds/redemption):

    ```js
    {
        to: 'state-service',
        message: {
            name: 'session.leave',
            sessionId: 'rsconf-2017',
            participantId: 'abcd-1234-qwer-5678',
        }
    }
    ```

3. [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'state-service',
        message: {
            name: 'participant.left',
            sessionId: 'rsconf-2017',
            participantId: 'abcd-1234-qwer-5678',
        }
    }
    ```

4. [fe-service](https://github.com/games4nerds/front-end-service) --> [_qd-ui](https://github.com/games4nerds/_qd-ui):

    GameMaster

    ```js
    {
        to: '_qd-ui',
        message: {
            name: 'participant.left',
            participantId: 'abcd-1234-qwer-5678'
        }
    }
    ```
