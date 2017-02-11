1. ??? ➡️ [state-service](https://github.com/games4nerds/redemption)

    ```js
    {
        to: 'state-service',
        message: {
            name: 'puzzle.create',
            puzzle: {
                name: 'Unique age',
                input{JSON}: '...',
                expected{JSON}: '...',
                timeLimit: 180, // s
                sandboxSettings: {
                    timeout: 50, // ms
                    reloadWorkers: false,
                    refillWorkers: false
                }
            }
        }
    }
    ```

2. [state-service](https://github.com/games4nerds/redemption) ➡️ ???

    ```js
    {
        to: '???',
        message: {
            name: 'puzzle.created',
            puzzle: {
                id: '...',
                name: 'Unique age',
                input{JSON}: '...',
                expected{JSON}: '...',
                timeLimit: 180, // s
                sandboxSettings: {
                    timeout: 50, // ms
                    reloadWorkers: false,
                    refillWorkers: false
                }
            }
        }
    }
    ```
