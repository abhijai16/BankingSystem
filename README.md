<p align="center">
  <img src="cover/cover.jpeg" alt="Banking System" width="900">
</p>

# Banking System

A Java console banking simulator that keeps both sides of a transfer in sync. Open accounts, deposit or withdraw rupees, send a payment, and inspect the matching entries on both statements. Restart the app to pick up where you left off.

[Run locally](#run-locally) · [Try a transfer](#try-a-transfer-twice) · [Design](#how-a-transfer-works) · [Tests](#tests-and-packaging) · [MIT](LICENSE)

## Run locally

Use **JDK 25**. The build targets Java 17 bytecode, but the [entry point](src/main/java/com/abhijai/banking/app/BankingApplication.java) declares a package-private `static void main`. Java 25 can launch it directly. If Java 21 reports a missing main method, check `java -version` and `JAVA_HOME`.

```sh
git clone https://github.com/abhijai16/BankingSystem.git
cd BankingSystem
java -jar BankingSystem.jar --data-dir practice-data
```

Keep the bundled `lib/` directory next to the JAR. Using `practice-data` starts a separate set of accounts and leaves the example data in `data/` alone. Use the same directory on your next run.

To run from source, use the included Gradle wrapper. On Windows, replace `./gradlew` with `.\gradlew.bat`.

```sh
./gradlew --console=plain run --args="--data-dir practice-data"
```

## Try a transfer twice

1. Choose **1. Register**. Registration signs you in. Use a demo login and a password of 8–128 characters.
2. Choose **1. Open account** twice. Deposit `1000` in the first account and `500` in the second. Use **2. My accounts** to find their numbers.
3. Choose **5. Transfer**. Send `200` from the first account to the second with reference `demo-001`. Confirm with `y`.
4. Open **6. Statement** for each account. Look for the shared reference.

| Account | Opening balance | Entry for `demo-001` | Closing balance |
| --- | ---: | --- | ---: |
| Sender | ₹1,000.00 | `TRANSFER_OUT` −₹200.00 | ₹800.00 |
| Recipient | ₹500.00 | `TRANSFER_IN` +₹200.00 | ₹700.00 |

Repeat the transfer with exactly the same details and reference. The service returns the existing receipt and both balances stay the same. This is **idempotency**. Change the amount while keeping the reference and the service rejects the request. For a new payment, press Enter at the reference prompt to generate a fresh ID.

## How a transfer works

```mermaid
flowchart TD
    A[Lock and load the latest snapshot] --> B{Sender owns the account?}
    B -->|No| X[Reject without saving]
    B -->|Yes| C{Reference check}
    C -->|Same payment| D[Return existing receipt]
    C -->|Different payment| X
    C -->|New| E[Check amount and apply both balance changes]
    E -->|Failure| X
    E -->|Success| F[Record two entries and save one snapshot]
```

[TransactionService](src/main/java/com/abhijai/banking/service/TransactionService.java) runs the debit and credit inside one [repository update](src/main/java/com/abhijai/banking/persistence/json/JsonBankingRepository.java). If the recipient account is closed, the credit fails after the in-memory debit. The update exits before saving, so neither account changes on disk.

- [Money](src/main/java/com/abhijai/banking/domain/Money.java) represents rupees and paise with two-decimal `BigDecimal` values.
- [AccountService](src/main/java/com/abhijai/banking/service/AccountService.java) supports multiple accounts per customer. Closing an account requires a zero balance and preserves its statement.
- [AuthenticationService](src/main/java/com/abhijai/banking/service/AuthenticationService.java) handles sign-in and credential changes. Five failed login attempts trigger a five-minute cooldown by default.

The [configuration file](src/main/resources/banking.properties) also sets the minimum opening deposit to ₹500 and the range for each deposit, withdrawal or transfer to ₹1–₹1,00,000.

## Storage and recovery

The data directory contains `banking.json` for the current state, `banking.json.bak` for the previous saved state and `banking.lock` to coordinate writers. Account and transaction details are readable in the JSON. Use fictional data and keep personal snapshots out of Git.

If the current file is missing or damaged and a backup exists, run the following command. Recovery preserves a damaged file, refuses to replace a valid snapshot and exits after restoring. Start the app again to inspect the recovered balances.

```sh
java -jar BankingSystem.jar --data-dir practice-data --restore-backup
```

## Tests and packaging

```sh
./gradlew test
./gradlew portable
java -jar build/portable/BankingSystem.jar --data-dir practice-data
```

Open `build/reports/tests/test/index.html` for the test report. [BankingWorkflowTest](src/test/java/com/abhijai/banking/service/BankingWorkflowTest.java) exercises retries, rejected transfers, concurrent deposits and persistence across restarts. Distribute the entire `build/portable/` folder so the runtime libraries travel with the JAR.

## License

[MIT License](LICENSE) · Abhijai Jaiswal
