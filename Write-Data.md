# Write Data

## Sync Based

After applying a document to a player with `crc.data.sync` you can simply set values.

```ts
await crc.data.setValue(player, 'something', 'hello world!');
```

```ts
async function addBank(player: alt.Player, amount: number) {
    amount = Math.abs(amount);

    let originalValue = crc.data.getValue<number>(player, 'bank');
    if (!originalValue) {
        originalValue = 0;
    }

    await crc.data.setValue(player, 'bank', originalValue + amount);
}

async function subBank(player: alt.Player, amount: number) {
    amount = Math.abs(amount);

    let originalValue = crc.data.getValue<number>(player, 'bank');
    if (!originalValue || originalValue - amount < 0) {
        console.log(`removal request exceeded bank balance`);
        return;
    }

    await crc.data.setValue(player, 'bank', originalValue - amount);
}
```

## Custom

The example below shows how to create a collection called `account` which works with regular username / password based logins.

```ts
interface Account {
    _id?: string;
    username: string;
    password: string;
}

const COLLECTION_NAME = 'account';

async function createAccount(username: string, password: string) {
    // Protected plain text password in-database
    const passwordHash = crc.utility.password.create(password);

    // This creates a new document for the username and uses the hashed password.
    const documentID = await crc.database.create<Account>(
        { id: data.id, username, password: passwordHash },
        COLLECTION_NAME
    );

    return await crc.database.get<I.Account>({ _id: documentID }, COLLECTION_NAME);
}

async function loginOrRegister(player: alt.Player, username: string, password: string) {
    // Lookup account by username
    let account: Account = await crc.database.get<Account>({ username }, COLLECTION_NAME);
    if (!account) {
      account = await createAccount(username, password);
    }
    
    // Check if the password matches, if not cancel
    if (!crc.utility.password.check(password, account.password)) {
       // Add cancel logic here...
       return;
    }

    // the variable `account` belongs to the player that connected
    // do something else with the account
    console.log(account)
}
```