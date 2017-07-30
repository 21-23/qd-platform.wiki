### Sandbox container starts:

1. [zandbak-service](https://github.com/games4nerds/zandbak-service) --> [arnaux](https://github.com/21-23/arnaux):

    ```js
    {
        to: 'sandbox-service',
        message: {
            name: 'checkin',
            identity: 'sandbox-service'
        }
    }
    ```

2. [zandbak-service](https://github.com/games4nerds/zandbak-service) --> [redemption](https://github.com/games4nerds/redemption):

    ```js
    {
        to: 'state-service',
        message: {
            name: 'sandbox.connected'
        }
    }
    ```

3. IF session is in progress (round is in progress) [redemption](https://github.com/games4nerds/redemption) --> [zandbak-service](https://github.com/games4nerds/zandbak-service):

    ```js
    {
        to: 'sandbox-service',
        message: {
            name: 'sandbox.set',
            input{JSON}: '[]',
            expected{JSON}: '[]',
            hidden: [
                { input{JSON}: '[][]', expected{JSON}: '[][]' }
            ]
            settings: {
                timeout: 50,
                reloadWorkers: false,
                refillWorkers: false
            }
        }
    }
    ```
