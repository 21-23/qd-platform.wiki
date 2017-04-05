### ❓ Game master selects a puzzle (click on puzzle number 4):

1. [_qd-ui](https://github.com/games4nerds/_qd-ui) -> [fe-service](https://github.com/games4nerds/front-end-service):

    ```js
    {
        to: 'front-service',
        message: {
            name: 'puzzleIndex.set',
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
