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
            error{undefined|String}: "PipeError: EPIPE",
            result{undefined|String}: "[14, 18]",
            correct{correct|partial|incorrect|undefined}: 'incorrect'
        }
    }
    ```
5. [redemption](https://github.com/games4nerds/redemption) --> [fe-service](https://github.com/games4nerds/front-end-service): 

    ```js
    {
        to: 'front-service',            
        message: {
            name: 'solution.evaluated',
            sessionId: 'rs-conf-2017',
            participantId: 'abcd-1234-qwer-5678',
            error{undefined|String}: "TypeError: :(",
            result{undefined|String}: "[14, 18]",
            time: 201200, //ms
            length: 37,
            correct{correct|partial|incorrect|undefined}: 'incorrect'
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
            error{null|String}: "TypeError: :(",
            result{null|String}: "[14, 18]",
            time: 2, //s
            correct{correct|partial|incorrect|undefined}: 'incorrect'
        }
    }
    ```

    GameMaster:
    ```js
    {
        to: '_qd-ui',            
        message: {
            name: 'participant.solution',
            participantId: 'abcd-1234-qwer-5678',
            time: 2, //s
            length: 37,
            correct{correct|partial|incorrect|undefined}: 'incorrect'
        }
    }
    ```
