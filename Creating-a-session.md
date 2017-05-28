1. ??? ➡️ [state-service](https://github.com/games4nerds/redemption)

    ```js
    {
        to: 'state-service',
        message: {
            name: 'session.create',
            gameMasterId: "ggygax",
            alias: "rs-noumea-2037",
            puzzles: [
                "5896695051468e81a900000a",
                "5896695051468e81a900000b"
            ]
        }
    }
    ```

2. [state-service](https://github.com/games4nerds/redemption) ➡️ ???

    ```js
    {
        to: '???',
        message: {
            name: 'session.created',
            sessionId: "58d9773951468e3b92000000"
        }
    }
    ```
