### ❓ Game master stops the round (click on the "Stop" button):

1. [_qd-ui](https://github.com/games4nerds/_qd-ui) -> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'front-service',
        message: {
            name: 'round.stop'
        }
    }
    ```

2. [fe-service](https://github.com/games4nerds/front-end-service) --> 
[redemption](https://github.com/games4nerds/redemption):

    ```js
    {
        to: 'state-service',
        message: {
            name: 'round.stop',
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
                displayName: 'John Walker'
                time: 12, // s
                length: 37,
                correct: false
            }],
            aggregateScore: [{
                participantId: 'abcd-1234-qwer-5678',
                displayName: 'John Walker'
                time: 12 // s
            }]
        }
    }
    ```